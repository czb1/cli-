# CLI 全量源码汇总

> 本文档汇总 `cli/` 目录下全部非测试 Go 源码（`*.go`，不含 `*_test.go`），每段开头标注原文件路径。


---

## `cli/cmd/coreinsight-cli/main.go`

```go
package main

import (
	"os"

	"coreinsight-cli/internal/cli"
)

func main() {
	os.Exit(cli.Run(os.Args[1:]))
}
```

---

## `cli/internal/cli/archive.go`

```go
package cli

import (
	"archive/zip"
	"fmt"
	"io"
	"os"
	"path/filepath"
	"strings"
)

// resolveOutputDir 解析输出目录：空值落到当前工作目录，并确保目录存在。
func resolveOutputDir(flagValue string) (string, error) {
	dir := strings.TrimSpace(flagValue)
	if dir == "" {
		dir = "."
	}
	abs, err := filepath.Abs(dir)
	if err != nil {
		return "", err
	}
	if err := os.MkdirAll(abs, 0o755); err != nil {
		return "", err
	}
	return abs, nil
}

// extractZipArchive 解压 ZIP 到 destDir 下并返回解压后的目录。
// 所有文件条目共享同一顶层目录时，结果为 destDir/<顶层目录>；
// 否则解压到 destDir/<fallbackName>。同名路径会被覆盖。
func extractZipArchive(zipPath, destDir, fallbackName string) (string, error) {
	r, err := zip.OpenReader(zipPath)
	if err != nil {
		return "", err
	}
	defer r.Close()

	root := ""
	hasTopFile := false
	for _, f := range r.File {
		if f.FileInfo().IsDir() {
			continue
		}
		name := filepath.ToSlash(f.Name)
		if !filepath.IsLocal(name) {
			return "", fmt.Errorf("压缩包内含不安全路径: %s", f.Name)
		}
		seg := strings.SplitN(name, "/", 2)
		if len(seg) == 1 {
			hasTopFile = true
			continue
		}
		if root == "" {
			root = seg[0]
		} else if seg[0] != root {
			root = ""
			break
		}
	}
	dest := fallbackName
	if root == "" || hasTopFile {
		if !filepath.IsLocal(dest) {
			return "", fmt.Errorf("解压目录名不合法: %s", dest)
		}
		dest = filepath.Join(destDir, dest)
	} else {
		// 所有条目已带同一顶层目录名，直接解压到 destDir，
		// 由条目自身路径构成 destDir/<顶层目录>/... 。
		dest = filepath.Join(destDir, root)
	}
	if err := os.MkdirAll(dest, 0o755); err != nil {
		return "", err
	}

	for _, f := range r.File {
		base := dest
		if root != "" && !hasTopFile {
			base = destDir
		}
		if err := extractZipEntry(f, base); err != nil {
			return "", err
		}
	}
	return dest, nil
}

func extractZipEntry(f *zip.File, destDir string) error {
	name := filepath.ToSlash(f.Name)
	if !filepath.IsLocal(name) {
		return fmt.Errorf("压缩包内含不安全路径: %s", f.Name)
	}
	target := filepath.Join(destDir, filepath.FromSlash(name))
	if f.FileInfo().IsDir() {
		return os.MkdirAll(target, 0o755)
	}
	if err := os.MkdirAll(filepath.Dir(target), 0o755); err != nil {
		return err
	}
	src, err := f.Open()
	if err != nil {
		return err
	}
	defer src.Close()
	dst, err := os.OpenFile(target, os.O_CREATE|os.O_WRONLY|os.O_TRUNC, f.Mode())
	if err != nil {
		return err
	}
	_, copyErr := io.Copy(dst, src)
	closeErr := dst.Close()
	if copyErr != nil {
		return copyErr
	}
	return closeErr
}
```

---

## `cli/internal/cli/auth.go`

```go
package cli

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"errors"
	"flag"
	"fmt"
	"net/http"
	"os"
	"os/exec"
	"runtime"
	"strings"
	"time"
)

// devUC 浏览器授权登录接口路径，与 agentcenter CLI 完全一致：
//
//	GET <marketBaseURL>/mcpService/external/v1/auth/devUC/authorizeUrl?fromSource=<key>
//	GET <marketBaseURL>/mcpService/external/v1/auth/devUC/token?fromSource=<key>
const (
	devUCAuthorizePath = "/mcpService/external/v1/auth/devUC/authorizeUrl"
	devUCTokenPath     = "/mcpService/external/v1/auth/devUC/token"
)

// pollInterval / pollMaxRetry 声明为 var 便于测试覆盖加速轮询。
var (
	pollInterval  = 1 * time.Second
	pollMaxRetry  = 60
	fromSourceFn  = defaultFromSource
	openBrowserFn = openBrowser
)

var errUnauthenticated = errors.New("unauthenticated")
var errAuthorizationTimeout = errors.New("授权超时：未在时限内收到本次浏览器授权的 token")

type loginOpts struct {
	callerID      string
	noBrowser     bool
	timeoutSecs   int
	method        string
	username      string
	password      string
	passwordStdin bool
	body          string
	bodyFile      string
}

func runAuth(rt *Runtime, args []string) error {
	if len(args) == 0 || args[0] == "--help" || args[0] == "-h" {
		authHelp()
		return nil
	}
	switch args[0] {
	case "login":
		return runAuthLogin(rt, args[1:])
	case "logout":
		return runAuthLogout(rt)
	case "status":
		return runAuthStatus(rt, args[1:])
	default:
		return fmt.Errorf("未知 auth 子命令: %s", args[0])
	}
}

func runAuthLogin(rt *Runtime, args []string) error {
	var o loginOpts
	fs := newFS("auth login")
	fs.StringVar(&o.method, "method", "", "登录方式 browser/password；默认浏览器，显式账密参数选择密码登录")
	fs.StringVar(&o.username, "username", "", "账号密码登录的工号，同时绑定为 caller_id")
	fs.StringVar(&o.username, "u", "", "--username 的简写")
	fs.StringVar(&o.password, "password", "", "密码；推荐使用交互输入或 --password-stdin")
	fs.StringVar(&o.password, "p", "", "--password 的简写")
	fs.BoolVar(&o.passwordStdin, "password-stdin", false, "从标准输入读取密码")
	fs.StringVar(&o.body, "body", "", "原始登录 JSON 请求体")
	fs.StringVar(&o.bodyFile, "body-file", "", "从文件读取原始登录 JSON，优先于 --body")
	fs.StringVar(&o.callerID, "caller_id", "", "本次登录绑定的调用者工号，后续业务命令自动携带")
	fs.BoolVar(&o.noBrowser, "no-browser", false, "不自动打开浏览器，仅打印授权链接供手动复制")
	fs.IntVar(&o.timeoutSecs, "timeout", pollMaxRetry, "授权轮询超时秒数（默认 60）")
	if err := fs.Parse(args); err != nil {
		if errors.Is(err, flag.ErrHelp) {
			authLoginHelp()
			return nil
		}
		return err
	}
	if o.timeoutSecs <= 0 {
		return fmt.Errorf("--timeout 必须为正整数秒")
	}
	if fs.NArg() != 0 {
		return fmt.Errorf("auth login 不接受位置参数")
	}
	set := make(map[string]bool)
	fs.Visit(func(f *flag.Flag) { set[f.Name] = true })
	credentials := set["username"] || set["u"] || set["password"] || set["p"] || o.passwordStdin || set["body"] || set["body-file"]
	switch o.method {
	case "", "browser", "password":
	default:
		return fmt.Errorf("--method 必须为 browser 或 password")
	}
	if o.method == "browser" && credentials {
		return fmt.Errorf("--method browser 不能与账号密码参数一起使用")
	}
	if o.method == "password" || credentials {
		if o.noBrowser || set["timeout"] {
			return fmt.Errorf("密码登录不使用 --no-browser 或登录后的 --timeout；HTTP 超时请放在 auth login 之前")
		}
		return runPasswordLogin(rt, &o, set)
	}

	o.callerID = strings.TrimSpace(o.callerID)
	if err := required("caller_id", o.callerID); err != nil {
		return fmt.Errorf("登录时需输入一次调用者工号：coreinsight-cli auth login --caller_id <工号>；后续调用自动读取会话")
	}

	id := requestID()
	market := rt.MarketServer
	if market == "" {
		failure(id, codeInternalError, "No Market Server", "未配置市场服务地址，请使用 --market-server 或环境变量 COREINSIGHT_MARKET_SERVER 指定")
		return errHandled
	}
	fromSource, err := fromSourceFn()
	if err != nil {
		failure(id, codeInternalError, "Authorization Initialization Failed", "无法生成本次授权标识")
		return errHandled
	}

	// 1. 请求授权 URL
	authURL, err := fetchAuthorizeURL(rt, market, fromSource)
	if err != nil {
		failure(id, codeInternalError, "Request Authorize URL Failed", err.Error())
		return errHandled
	}

	// 2. 打开浏览器（或仅打印链接）
	fmt.Fprintf(os.Stderr, "请在浏览器中完成授权。若未自动打开，请手动复制以下链接：\n  %s\n", authURL)
	browserLaunched := false
	if !o.noBrowser {
		if err := openBrowserFn(authURL); err != nil {
			fmt.Fprintf(os.Stderr, "[警告] 自动打开浏览器失败：%v，请手动复制上方链接。\n", err)
		} else {
			browserLaunched = true
		}
	}

	// 3. 轮询 token
	token, err := pollToken(rt, market, fromSource, o.timeoutSecs)
	if err != nil {
		message := "Authorization Failed"
		if errors.Is(err, errAuthorizationTimeout) {
			message = "Authorization Timeout"
		}
		failure(id, codeInternalError, message, err.Error())
		return errHandled
	}

	// 4. 后端未提供有效期；不据此推断 token 永久有效。
	sess := &Session{
		Token:    token,
		CallerID: o.callerID,
		Server:   rt.AuthServer,
		Market:   market,
		SavedAt:  time.Now().Format(time.RFC3339),
	}
	if err := saveSession(sess); err != nil {
		failure(id, codeInternalError, "Session Save Failed", err.Error())
		return errHandled
	}
	rt.Session = sess

	success(id, map[string]interface{}{
		"authenticated":              true,
		"credential_state":           "stored",
		"server_verified":            false,
		"source":                     "devuc_token_response",
		"method":                     "browser",
		"caller_id":                  sess.callerID(),
		"caller_id_bound":            true,
		"caller_id_source":           "login_input",
		"browser_open_requested":     !o.noBrowser,
		"browser_launcher_succeeded": browserLaunched,
		"hint":                       "已获取并保存本次授权返回的凭证；尚未验证业务接口。saved_at 是本地保存时间，不是用户点击授权的时间。",
		"server":                     rt.AuthServer,
		"market":                     market,
		"token":                      maskedToken(token),
		"session_file":               sessionFile(),
		"saved_at":                   sess.SavedAt,
		"expires_at":                 nullable(sess.ExpiresAt),
	})
	return nil
}

// fetchAuthorizeURL 向市场服务请求 devUC 授权页 URL。
// 响应可能是纯字符串，也可能是 {"code":200,"data":"<url>"} 形式，二者均兼容。
func fetchAuthorizeURL(rt *Runtime, market, fromSource string) (string, error) {
	fullURL := market + devUCAuthorizePath + "?fromSource=" + fromSource
	if rt.Debug {
		fmt.Fprintf(os.Stderr, "[debug] 请求 devUC 授权链接\n")
	}
	req, err := http.NewRequest(http.MethodGet, fullURL, nil)
	if err != nil {
		return "", err
	}
	req.Header.Set("Accept", "application/json")
	resp, err := rt.httpClient().Do(req)
	if err != nil {
		return "", fmt.Errorf("授权页请求失败，请检查市场地址、网络和超时设置")
	}
	defer resp.Body.Close()
	raw, err := readAuthResponse(resp)
	if err != nil {
		return "", err
	}
	value, err := authResponseString(raw)
	if err != nil {
		return "", err
	}
	if !validAuthorizeURL(value) {
		return "", fmt.Errorf("授权页响应不是有效的 HTTP(S) URL")
	}
	return value, nil
}

// pollToken 轮询 devUC token 接口，直到拿到非空 token 或超时。
func pollToken(rt *Runtime, market, fromSource string, maxRetry int) (string, error) {
	fullURL := market + devUCTokenPath + "?fromSource=" + fromSource
	ctx, cancel := context.WithTimeout(context.Background(), time.Duration(maxRetry)*pollInterval)
	defer cancel()
	for i := 0; i < maxRetry; i++ {
		if rt.Debug {
			fmt.Fprintf(os.Stderr, "[debug] poll token attempt %d/%d\n", i+1, maxRetry)
		}
		req, err := http.NewRequestWithContext(ctx, http.MethodGet, fullURL, nil)
		if err != nil {
			return "", err
		}
		req.Header.Set("Accept", "application/json")
		resp, err := rt.httpClient().Do(req)
		if err != nil {
			if ctx.Err() != nil {
				return "", errAuthorizationTimeout
			}
			return "", fmt.Errorf("token 请求失败，请检查市场地址、网络和超时设置")
		}
		raw, err := readAuthResponse(resp)
		_ = resp.Body.Close()
		if err != nil {
			if ctx.Err() != nil {
				return "", errAuthorizationTimeout
			}
			return "", err
		}
		token, err := extractToken(raw)
		if err != nil {
			return "", err
		}
		if token != "" {
			return token, nil
		}
		timer := time.NewTimer(pollInterval)
		select {
		case <-ctx.Done():
			timer.Stop()
			return "", errAuthorizationTimeout
		case <-timer.C:
		}
	}
	return "", errAuthorizationTimeout
}

// 每次显式登录创建独立授权事务，不用机器固定标识找回历史 token。
func defaultFromSource() (string, error) {
	var nonce [32]byte
	if _, err := rand.Read(nonce[:]); err != nil {
		return "", err
	}
	return hex.EncodeToString(nonce[:]), nil
}

// openBrowser 跨平台打开默认浏览器。
// 等待启动命令结束以捕获失败；成功不等于窗口可见或用户已确认授权。
func openBrowser(url string) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	return browserCommand(ctx, runtime.GOOS, url).Run()
}

func browserCommand(ctx context.Context, platform, url string) *exec.Cmd {
	var cmd *exec.Cmd
	switch platform {
	case "windows":
		cmd = exec.CommandContext(ctx, "powershell", "-NoProfile", "-NonInteractive", "-Command",
			"$ErrorActionPreference = 'Stop'; Start-Process -FilePath '"+strings.ReplaceAll(url, "'", "''")+"'")
	case "darwin":
		cmd = exec.CommandContext(ctx, "open", url)
	default:
		cmd = exec.CommandContext(ctx, "xdg-open", url)
	}
	cmd.Stdin = nil
	cmd.Stdout = nil
	cmd.Stderr = nil
	return cmd
}

func runAuthStatus(rt *Runtime, args []string) error {
	if hasHelp(args) {
		authStatusHelp()
		return nil
	}
	if len(args) > 0 {
		return fmt.Errorf("auth status 不接受位置参数")
	}
	id := requestID()
	if rt.Session == nil {
		failure(id, codeUnauthenticated, "Not Authenticated", map[string]interface{}{"authenticated": false, "reason": "no_session", "session_file": sessionFile(), "hint": "请执行: coreinsight-cli auth login --caller_id <工号>（浏览器授权登录）"})
		return errUnauthenticated
	}
	if expired, reason := rt.Session.expired(); expired {
		failure(id, codeUnauthenticated, "Session Invalid", map[string]interface{}{"authenticated": false, "reason": reason, "username": rt.Session.Username, "saved_at": rt.Session.SavedAt, "expires_at": nullable(rt.Session.ExpiresAt), "session_file": sessionFile(), "hint": "本地会话无效或已过期，请重新执行: coreinsight-cli auth login --caller_id <工号>（浏览器授权登录）"})
		return errUnauthenticated
	}
	success(id, map[string]interface{}{
		"authenticated":    true,
		"credential_state": "stored",
		"server_verified":  false,
		"hint":             "仅检查本地凭证；尚未验证服务端授权。saved_at 是本地保存时间，不是浏览器授权时间。",
		"source":           "session_file",
		"username":         nullable(rt.Session.Username),
		"caller_id":        nullable(rt.Session.callerID()),
		"caller_id_bound":  rt.Session.callerID() != "",
		"server":           rt.AuthServer,
		"market":           nullable(rt.Session.Market),
		"token":            maskedToken(rt.Session.Token),
		"cookie":           maskedCookie(rt.Session.Cookie),
		"session_file":     sessionFile(),
		"saved_at":         rt.Session.SavedAt,
		"expires_at":       nullable(rt.Session.ExpiresAt),
		"age_seconds":      rt.Session.ageSeconds(),
	})
	return nil
}

func runAuthLogout(rt *Runtime) error {
	removed, err := clearSession()
	if err != nil {
		return err
	}
	rt.Session = nil
	success(requestID(), map[string]interface{}{"authenticated": false, "cleared": removed, "session_file": sessionFile()})
	return nil
}

func maskedToken(token string) string {
	if token == "" {
		return ""
	}
	if len(token) <= 8 {
		return strings.Repeat("*", len(token))
	}
	return token[:3] + "******" + token[len(token)-3:]
}

func authHelp() {
	plainHelp("用法:\n  coreinsight-cli auth login --caller_id <工号> [登录参数]  默认浏览器\n  coreinsight-cli auth login --username <工号> [密码参数]  账号密码登录\n  coreinsight-cli auth status\n  coreinsight-cli auth logout\n")
}
func authLoginHelp() {
	plainHelp(`用法:
  coreinsight-cli auth login --caller_id <工号>
  coreinsight-cli auth login --caller_id <工号> --no-browser
  coreinsight-cli auth login --caller_id <工号> --timeout 120
  coreinsight-cli auth login --username <工号>
  coreinsight-cli auth login --username <工号> --password-stdin
  coreinsight-cli auth login --username <工号> --password <密码>
  coreinsight-cli auth login --method password
  coreinsight-cli auth login --body-file <登录JSON文件>

默认使用浏览器；显式 --username/-u、--password/-p、--password-stdin、--body 或 --body-file
选择账号密码登录，也可使用 --method password。环境变量本身不切换默认方式。
--method browser 与账密参数不能混用；--no-browser 只用于浏览器授权。

浏览器授权登录（复用 agentcenter devUC 流程）:
  1. 每次生成新的随机授权标识，向市场服务请求授权页 URL
  2. 自动打开默认浏览器（--no-browser 则仅打印链接供手动复制）
  3. 用户在浏览器完成授权，CLI 轮询后端获取 token
  4. 校验成功响应后，将 token 和本次输入的 caller_id 一起保存到会话

参数:
  --caller_id <工号>  浏览器登录必填；密码登录自动使用 username，若传入则必须一致
  --no-browser        不自动打开浏览器，仅打印授权链接
  --timeout <seconds> 授权轮询超时秒数（默认 60）
  --market-server <url> 覆盖市场服务地址（默认 https://agent.huawei.com，可用环境变量 COREINSIGHT_MARKET_SERVER）

账号密码登录（POST https://login.huawei.com/login1/rest/hwidcenter/login）:
  --username/-u <工号>  登录账号；未传时读取 COREINSIGHT_AUTH_USERNAME，再读 OMRES_AUTH_USERNAME
  显式选择密码方式但未提供账号时，可在终端交互输入工号。
  --password/-p <密码>  直接传入密码（可能留在命令历史或进程参数，推荐以下方式）
  --password-stdin     从标准输入读取密码，不能与 --password 同时使用
  未指定密码时读取 COREINSIGHT_AUTH_PASSWORD，再读 OMRES_AUTH_PASSWORD，最后尝试终端无回显输入。
  --body <JSON> / --body-file <文件>  原始请求体，文件优先；不补写或覆盖请求字段
  原始请求体需含 loginAccount 工号（兼容 userName）；显式 username/caller_id 必须与其一致。
  --method password    显式选择密码登录，可配合上述环境变量用于脚本
  --auth-server <url>  覆盖密码登录服务，可用 COREINSIGHT_AUTH_SERVER；不影响 devUC
  普通账密请求体含 loginAccount/uid/password/appId/lang/cid/encryptedPasswordSwitch。
  loginAccount 和 uid 均取登录工号；appId=com.huawei.so.iam.iam_heds，lang=zh_CN，
  cid 为空，encryptedPasswordSwitch=off。HTTP 2xx、业务 code=0 且有有效 Cookie 才保存。
  会话不存储密码或原始请求体。
  HTTP 超时放在命令前，例如: coreinsight-cli --timeout 30 auth login --username <工号>

注: --no-browser 仅关闭自动打开，仍需完成本次授权。已有浏览器 SSO
    可能自动完成授权。后端未返回有效期不代表 token 永久有效。
    auth status 只检查本地凭证，不验证服务端。logout 只清除本地凭证。
    浏览器 caller_id 由本次输入，并非服务端返回的已验证身份；请填当前 SSO 账号工号。
    密码登录将 username 绑定为 caller_id；业务请求使用 Cookie，不继承旧 token。
    user_id 是检索过滤字段，不作为登录身份；业务命令不能覆盖会话 caller_id。
`)
}
func authStatusHelp() {
	plainHelp("用法:\n  coreinsight-cli auth status\n\n退出码: 0=本地存在格式有效且未标记过期的凭证，3=本地凭证缺失/无效/过期。\n不会请求服务端验证；server_verified 固定为 false。\ncaller_id_bound=false 表示旧会话未绑定工号；执行需要调用者身份的任务前，请 auth login --caller_id <工号>。\n")
}
```

---

## `cli/internal/cli/auth_password.go`

```go
package cli

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"strings"
	"time"
)

// IDaaS password login uses its own endpoint and payload, independently of devUC.
const passwordLoginPath = "/rest/hwidcenter/login"

func runPasswordLogin(rt *Runtime, o *loginOpts, set map[string]bool) error {
	body, username, err := buildPasswordLoginBody(o, set)
	if err != nil {
		return err
	}
	if set["caller_id"] && strings.TrimSpace(o.callerID) != username {
		return fmt.Errorf("密码登录的 --caller_id 必须与登录工号一致；通常可省略，自动绑定登录账号")
	}
	if !validAuthorizeURL(rt.AuthServer) {
		return fmt.Errorf("账号密码登录地址无效，请检查 --auth-server 或 COREINSIGHT_AUTH_SERVER")
	}
	cookie, expires, err := requestPasswordLogin(rt, body)
	if err != nil {
		failure(requestID(), codeBackendError, "Password Login Failed", err.Error())
		return errHandled
	}
	sess := &Session{
		Cookie: cookie, Username: username, CallerID: username,
		Server: rt.AuthServer, SavedAt: time.Now().Format(time.RFC3339),
	}
	if !expires.IsZero() {
		sess.ExpiresAt = expires.Format(time.RFC3339)
	}
	if err := saveSession(sess); err != nil {
		failure(requestID(), codeInternalError, "Session Save Failed", err.Error())
		return errHandled
	}
	// Replace the previous session only after validation and persistence succeed.
	rt.Session = sess
	success(requestID(), map[string]interface{}{
		"authenticated": true, "credential_state": "stored", "server_verified": false,
		"source": "password_login_response", "method": "password", "username": username,
		"caller_id": username, "caller_id_bound": true, "caller_id_source": "login_username",
		"browser_open_requested": false, "browser_launcher_succeeded": false,
		"server": rt.AuthServer, "cookie": maskedCookie(cookie), "session_file": sessionFile(),
		"saved_at": sess.SavedAt, "expires_at": nullable(sess.ExpiresAt),
		"hint": "账号密码接口已返回成功和 Cookie，已绑定登录工号；尚未验证业务接口。",
	})
	return nil
}

func buildPasswordLoginBody(o *loginOpts, set map[string]bool) ([]byte, string, error) {
	// Preserve the original --body-file > --body > credential-fields order.
	// Raw JSON is sent unchanged, so callers can supply their IDaaS app fields.
	if set["body-file"] || set["body"] {
		const maxBodyBytes = 64 << 10
		raw := []byte(o.body)
		if set["body-file"] {
			f, err := os.Open(o.bodyFile)
			if err != nil {
				return nil, "", fmt.Errorf("无法读取登录 --body-file")
			}
			defer f.Close()
			raw, err = io.ReadAll(io.LimitReader(f, maxBodyBytes+1))
			if err != nil {
				return nil, "", fmt.Errorf("无法读取登录 --body-file")
			}
		}
		if len(raw) > maxBodyBytes {
			return nil, "", fmt.Errorf("登录 JSON 请求体过大")
		}
		var payload map[string]interface{}
		if json.Unmarshal(raw, &payload) != nil || payload == nil {
			return nil, "", fmt.Errorf("登录请求体必须是合法 JSON 对象")
		}
		username, _ := payload["loginAccount"].(string)
		legacyName, _ := payload["userName"].(string)
		if username == "" {
			username = legacyName
		} else if legacyName != "" && legacyName != username {
			return nil, "", fmt.Errorf("登录请求体中的账号字段不一致")
		}
		username = strings.TrimSpace(username)
		if username == "" {
			return nil, "", fmt.Errorf("登录请求体缺少 loginAccount 工号")
		}
		if (set["username"] || set["u"]) && strings.TrimSpace(o.username) != username {
			return nil, "", fmt.Errorf("--username 必须与登录请求体的工号一致")
		}
		return raw, username, nil
	}

	username := strings.TrimSpace(o.username)
	if !set["username"] && !set["u"] {
		username = strings.TrimSpace(os.Getenv("COREINSIGHT_AUTH_USERNAME"))
		if username == "" {
			username = strings.TrimSpace(os.Getenv("OMRES_AUTH_USERNAME"))
		}
		if username == "" && stdinIsTerminal() {
			var err error
			username, err = promptUsername()
			if err != nil {
				return nil, "", err
			}
		}
	}
	if username == "" {
		return nil, "", fmt.Errorf("密码登录缺少工号：请使用 --username、COREINSIGHT_AUTH_USERNAME 或 OMRES_AUTH_USERNAME")
	}
	password, err := resolveLoginPassword(o, set)
	if err != nil {
		return nil, "", err
	}
	body, err := json.Marshal(map[string]string{
		"loginAccount":            username,
		"uid":                     username,
		"password":                password,
		"lang":                    "zh_CN",
		"cid":                     "",
		"appId":                   "com.huawei.so.iam.iam_heds",
		"encryptedPasswordSwitch": "off",
	})
	return body, username, err
}

func resolveLoginPassword(o *loginOpts, set map[string]bool) (string, error) {
	explicit := set["password"] || set["p"]
	if o.passwordStdin && explicit {
		return "", fmt.Errorf("--password 与 --password-stdin 不能同时使用")
	}
	var password string
	switch {
	case o.passwordStdin:
		const maxPasswordBytes = 64 << 10
		raw, err := io.ReadAll(io.LimitReader(os.Stdin, maxPasswordBytes+1))
		if err != nil || len(raw) > maxPasswordBytes {
			return "", fmt.Errorf("读取密码失败或输入过长")
		}
		password = strings.TrimRight(string(raw), "\r\n")
	case explicit:
		password = o.password
	default:
		password = os.Getenv("COREINSIGHT_AUTH_PASSWORD")
		if password == "" {
			password = os.Getenv("OMRES_AUTH_PASSWORD")
		}
		if password == "" {
			if !stdinIsTerminal() {
				return "", fmt.Errorf("缺少密码：请使用 --password-stdin、COREINSIGHT_AUTH_PASSWORD / OMRES_AUTH_PASSWORD，或在终端执行 auth login --username <工号> 无回显输入")
			}
			var err error
			password, err = promptPassword()
			if err != nil {
				return "", err
			}
		}
	}
	if password == "" {
		return "", fmt.Errorf("密码不能为空")
	}
	return password, nil
}

func requestPasswordLogin(rt *Runtime, body []byte) (string, time.Time, error) {
	req, err := http.NewRequest(http.MethodPost, strings.TrimRight(rt.AuthServer, "/")+passwordLoginPath, bytes.NewReader(body))
	if err != nil {
		return "", time.Time{}, fmt.Errorf("无法创建账号密码登录请求")
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Accept", "application/json")
	if rt.Debug {
		fmt.Fprintln(os.Stderr, "[debug] 请求账号密码登录接口（凭证与响应不输出）")
	}
	client := rt.httpClient()
	defer client.CloseIdleConnections()
	// Never redirect a password-bearing request or mistake an SSO HTML page for success.
	client.CheckRedirect = func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse }
	resp, err := client.Do(req)
	if err != nil {
		return "", time.Time{}, fmt.Errorf("账号密码登录请求失败，请检查登录地址、网络和超时设置")
	}
	defer resp.Body.Close()
	raw, err := readAuthResponse(resp)
	if err != nil {
		return "", time.Time{}, err
	}
	var payload map[string]interface{}
	if err := json.Unmarshal(raw, &payload); err != nil || payload == nil {
		return "", time.Time{}, fmt.Errorf("账号密码登录接口未返回有效 JSON 对象")
	}
	if err := checkAuthSuccess(payload); err != nil {
		return "", time.Time{}, err
	}
	// IDaaS reports success via statusCode=0 (password login) or code=0 (legacy);
	// devUC's code=200 is a different contract handled by checkAuthSuccess.
	switch payload["statusCode"] {
	case float64(0), "0":
	default:
		switch payload["code"] {
		case float64(0), "0":
		default:
			return "", time.Time{}, fmt.Errorf("账号密码登录接口未返回成功业务码 0")
		}
	}
	cookie, expires := extractCookieWithExpiry(resp)
	if cookie == "" {
		return "", time.Time{}, fmt.Errorf("登录响应中没有可用的 Set-Cookie，未保存会话")
	}
	return cookie, expires, nil
}

func extractCookieWithExpiry(resp *http.Response) (string, time.Time) {
	// Keep the final value for each cookie name, including deletion cookies.
	values := make(map[string]*http.Cookie)
	var names []string
	for _, c := range resp.Cookies() {
		if _, exists := values[c.Name]; !exists {
			names = append(names, c.Name)
		}
		values[c.Name] = c
	}
	now := time.Now()
	var parts []string
	var earliest time.Time
	for _, name := range names {
		c := values[name]
		if c.Value == "" || c.MaxAge < 0 {
			continue
		}
		expires := c.Expires
		if c.MaxAge > 0 {
			expires = now.Add(time.Duration(c.MaxAge) * time.Second)
		}
		if !expires.IsZero() {
			if !expires.After(now) {
				continue
			}
			if earliest.IsZero() || expires.Before(earliest) {
				earliest = expires
			}
		}
		parts = append(parts, (&http.Cookie{Name: c.Name, Value: c.Value}).String())
	}
	return strings.Join(parts, "; "), earliest
}
```

---

## `cli/internal/cli/auth_response.go`

```go
package cli

import (
	"encoding/json"
	"fmt"
	"io"
	"mime"
	"net/http"
	"net/url"
	"regexp"
	"strings"
	"unicode"
)

// Errors deliberately omit response bodies: they can contain credentials or SSO URLs.
func readAuthResponse(resp *http.Response) ([]byte, error) {
	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		return nil, fmt.Errorf("授权接口返回 HTTP %d", resp.StatusCode)
	}
	mediaType, _, _ := mime.ParseMediaType(resp.Header.Get("Content-Type"))
	if mediaType == "text/html" || mediaType == "application/xhtml+xml" {
		return nil, fmt.Errorf("授权接口返回了 HTML 页面")
	}
	const maxResponseBytes = 64 << 10
	raw, err := io.ReadAll(io.LimitReader(resp.Body, maxResponseBytes+1))
	if err != nil {
		return nil, fmt.Errorf("读取授权接口响应失败")
	}
	if len(raw) > maxResponseBytes {
		return nil, fmt.Errorf("授权接口响应过大")
	}
	// Validate the actual payload below. Preserve the existing bare-string
	// URL/token contract independently of the declared media type.
	return raw, nil
}

// Accept the legacy plain-string format and explicit successful JSON envelopes.
// Empty/null responses and successful envelopes with missing/null data have no
// value yet: token polling treats them as pending, while URL fetching rejects
// them as invalid URLs. Never stringify JSON errors or non-string data into credentials.
func authResponseString(raw []byte) (string, error) {
	body := strings.TrimSpace(string(raw))
	if body == "" {
		return "", nil
	}
	var value interface{}
	if err := json.Unmarshal([]byte(body), &value); err != nil {
		if strings.ContainsAny(body[:1], "{[\"") {
			return "", fmt.Errorf("授权接口返回了无效 JSON")
		}
		return body, nil
	}
	switch v := value.(type) {
	case nil:
		return "", nil
	case string:
		return strings.TrimSpace(v), nil
	case map[string]interface{}:
		if err := checkAuthSuccess(v); err != nil {
			return "", err
		}
		// devUC can return {"code":200,"message":"OK"} before authorization
		// completes. Only after checking success may missing data mean pending.
		data := v["data"]
		if data == nil {
			return "", nil
		}
		if text, ok := data.(string); ok {
			return strings.TrimSpace(text), nil
		}
		return "", fmt.Errorf("授权接口 data 必须为字符串或 null")
	default:
		return "", fmt.Errorf("授权接口响应必须为字符串或成功 JSON 对象")
	}
}

// Both login methods require an explicit success marker. Do not echo backend
// messages: an error response can contain the password or session credentials.
func checkAuthSuccess(payload map[string]interface{}) error {
	hasSuccess := false
	if code, exists := payload["code"]; exists {
		switch code {
		case float64(0), float64(200), "0", "200":
			hasSuccess = true
		default:
			return fmt.Errorf("授权接口返回了非成功业务码")
		}
	}
	// IDaaS password login reports success via statusCode/statusText rather than code.
	if code, exists := payload["statusCode"]; exists {
		switch code {
		case float64(0), "0":
			hasSuccess = true
		default:
			return fmt.Errorf("授权接口返回了非成功业务码")
		}
	}
	if text, exists := payload["statusText"]; exists {
		if s, ok := text.(string); ok && strings.EqualFold(s, "SUCCESS") {
			hasSuccess = true
		} else if ok {
			return fmt.Errorf("授权接口未报告成功")
		}
	}
	if success, exists := payload["success"]; exists {
		if success != true {
			return fmt.Errorf("授权接口未报告成功")
		}
		hasSuccess = true
	}
	if !hasSuccess {
		return fmt.Errorf("授权接口 JSON 缺少明确的成功状态")
	}
	return nil
}

// Bearer-token syntax; do not impose JWT structure on opaque devUC tokens.
var bearerTokenPattern = regexp.MustCompile(`^[A-Za-z0-9._~+/-]+=*$`)

func validBearerToken(token string) bool {
	if !bearerTokenPattern.MatchString(token) {
		return false
	}
	switch strings.ToLower(token) {
	case "null", "nil", "undefined", "true", "false", "error", "unauthorized", "forbidden", "pending", "authorization_pending", "access_denied":
		return false
	}
	return true
}

func extractToken(raw []byte) (string, error) {
	token, err := authResponseString(raw)
	if err != nil || token == "" {
		return "", err
	}
	if !validBearerToken(token) {
		return "", fmt.Errorf("授权接口未返回格式有效的 token")
	}
	return token, nil
}

func validAuthorizeURL(value string) bool {
	if strings.IndexFunc(value, func(r rune) bool { return unicode.IsSpace(r) || unicode.IsControl(r) }) >= 0 {
		return false
	}
	u, err := url.Parse(value)
	return err == nil && (u.Scheme == "http" || u.Scheme == "https") && u.Hostname() != "" && u.User == nil
}
```

---

## `cli/internal/cli/codespec.go`

```go
package cli

import (
	"bytes"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"fmt"
	"io"
	"mime"
	"net/http"
	"net/url"
	"os"
	"path"
	"path/filepath"
	"strings"
)

func runCodespec(rt *Runtime, args []string) error {
	if len(args) == 0 || args[0] == "--help" || args[0] == "-h" || hasHelp(args[1:]) {
		codespecHelp()
		return nil
	}
	switch args[0] {
	case "infos":
		return runCodespecInfos(rt, args[1:])
	case "get":
		return runCodespecGet(rt, args[1:])
	default:
		return fmt.Errorf("未知 codespec 子命令: %s", args[0])
	}
}

func codespecHelp() {
	plainHelp(`coreinsight-cli codespec - 代码仓 spec 文档

用法:
  coreinsight-cli codespec infos --url <git-url> [--format table|json]
  coreinsight-cli codespec get --url <git-url> --branch <branch> [--commit_id <id>] [--output_path <目录>]

参数:
  --url <git-url>        代码仓 git URL（必填）
  --branch <branch>      目标分支；下载时必填
  --commit_id <id>       目标提交，默认服务端最新
  --output_path <dir>    ZIP 保存目录，默认当前工作目录
  --format <table|json>  infos 输出格式，默认 table
`)
}

func runCodespecInfos(rt *Runtime, args []string) error {
	fs := newFS("codespec infos")
	var repoURL, format string
	fs.StringVar(&repoURL, "url", "", "代码仓 git URL")
	fs.StringVar(&format, "format", "table", "输出格式")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("url", repoURL); err != nil {
		return err
	}
	data, err := fetchSpecAvailability(rt, repoURL, "", "")
	if err != nil {
		return err
	}
	branches, _ := data["available_branches"].([]interface{})
	if strings.EqualFold(format, "json") {
		result := map[string]interface{}{
			"repo_url":           repoURL,
			"total":              len(branches),
			"available_branches": branches,
		}
		success(requestID(), result)
		return nil
	}
	rows := make([][]string, 0, len(branches))
	for _, item := range branches {
		m, _ := item.(map[string]interface{})
		rows = append(rows, []string{
			scalarString(m["branch"]),
			scalarString(m["source_type"]),
			scalarString(m["commit_id"]),
			scalarString(m["workspace_id"]),
			scalarString(m["codewiki_project_id"]),
		})
	}
	printTable([]string{"BRANCH", "SOURCE_TYPE", "COMMIT_ID", "WORKSPACE_ID", "CODEWIKI_PROJECT_ID"}, rows)
	return nil
}

func runCodespecGet(rt *Runtime, args []string) error {
	fs := newFS("codespec get")
	var repoURL, branch, commitID, outputPath string
	fs.StringVar(&repoURL, "url", "", "代码仓 git URL")
	fs.StringVar(&branch, "branch", "", "目标分支")
	fs.StringVar(&commitID, "commit_id", "", "目标提交")
	fs.StringVar(&outputPath, "output_path", "", "ZIP 保存目录")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("url", repoURL); err != nil {
		return err
	}

	data, err := fetchSpecAvailability(rt, repoURL, branch, commitID)
	if err != nil {
		return err
	}
	branches, _ := data["available_branches"].([]interface{})
	names := branchNames(branches)
	if strings.TrimSpace(branch) == "" {
		return fmt.Errorf("缺少 --branch，可选分支：%s", strings.Join(names, ", "))
	}

	rec := findBranch(branches, branch)
	if rec == nil {
		return fmt.Errorf("分支 %s 无可用 spec 文档，可选分支：%s", branch, strings.Join(names, ", "))
	}

	body := map[string]interface{}{}
	codewikiID := strings.TrimSpace(scalarString(rec["codewiki_project_id"]))
	workspaceID := strings.TrimSpace(scalarString(rec["workspace_id"]))
	if codewikiID != "" {
		body["codewiki_project_id"] = codewikiID
		if rt.Session != nil {
			if employeeID := rt.Session.callerID(); employeeID != "" {
				body["employee_id"] = employeeID
			}
		}
	} else if workspaceID != "" {
		body["workspace_id"] = workspaceID
	} else {
		body["repo_url"] = repoURL
		body["branch"] = branch
		if commitID != "" {
			body["commit_id"] = commitID
		}
	}

	raw, err := json.Marshal(body)
	if err != nil {
		return err
	}
	req, err := http.NewRequest(http.MethodPost, rt.ChatServer+"/knowledgeCenter/codebase/download", bytes.NewReader(raw))
	if err != nil {
		return err
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Accept", "application/zip, application/octet-stream")
	rt.addSessionAuth(req)
	if rt.Debug {
		fmt.Fprintf(os.Stderr, "[debug] body: %s\n", raw)
	}
	resp, err := rt.httpClient().Do(req)
	if err != nil {
		return emitReqErr(err)
	}
	defer resp.Body.Close()
	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		msg, _ := io.ReadAll(io.LimitReader(resp.Body, 4096))
		return emitBackendErr(fmt.Errorf("下载失败: HTTP %s: %s", resp.Status, strings.TrimSpace(string(msg))), nil)
	}

	outDir, err := resolveOutputDir(outputPath)
	if err != nil {
		return fmt.Errorf("准备输出目录失败: %w", err)
	}
	name := specArchiveName(resp, repoURL, branch)
	dst := filepath.Join(outDir, filepath.Base(name))
	f, err := os.Create(dst)
	if err != nil {
		return err
	}
	hasher := sha256.New()
	n, copyErr := io.Copy(io.MultiWriter(f, hasher), resp.Body)
	closeErr := f.Close()
	if copyErr != nil {
		return copyErr
	}
	if closeErr != nil {
		return closeErr
	}
	abs, _ := filepath.Abs(dst)
	sourceType := scalarString(rec["source_type"])
	success(requestID(), map[string]interface{}{
		"repo_url":    repoURL,
		"branch":      branch,
		"source_type": sourceType,
		"path":        abs,
		"bytes":       n,
		"sha256":      hex.EncodeToString(hasher.Sum(nil)),
	})
	return nil
}

func fetchSpecAvailability(rt *Runtime, repoURL, branch, commitID string) (map[string]interface{}, error) {
	body := map[string]interface{}{"repo_url": strings.TrimSpace(repoURL)}
	if strings.TrimSpace(branch) != "" {
		body["branch"] = strings.TrimSpace(branch)
	}
	if strings.TrimSpace(commitID) != "" {
		body["commit_id"] = strings.TrimSpace(commitID)
	}
	resp, payload, err := rt.doJSON("POST", rt.ChatServer+"/knowledgeCenter/codebase/spec/availability", body, true)
	if err != nil {
		return nil, emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return nil, emitBackendErr(err, payload)
	}
	data, _ := dataField(payload).(map[string]interface{})
	if data == nil {
		return nil, emitBackendErr(fmt.Errorf("spec availability 接口未返回 data"), payload)
	}
	return data, nil
}

func branchNames(branches []interface{}) []string {
	names := make([]string, 0, len(branches))
	for _, item := range branches {
		m, _ := item.(map[string]interface{})
		if name := strings.TrimSpace(scalarString(m["branch"])); name != "" {
			names = append(names, name)
		}
	}
	return names
}

func findBranch(branches []interface{}, branch string) map[string]interface{} {
	for _, item := range branches {
		m, _ := item.(map[string]interface{})
		if scalarString(m["branch"]) == branch {
			return m
		}
	}
	return nil
}

func specArchiveName(resp *http.Response, repoURL, branch string) string {
	if cd := resp.Header.Get("Content-Disposition"); cd != "" {
		if _, params, err := mime.ParseMediaType(cd); err == nil {
			if name := strings.TrimSpace(params["filename"]); name != "" {
				return filepath.Base(name)
			}
		}
	}
	repoName := "codebase"
	if u, err := url.Parse(repoURL); err == nil {
		if base := strings.TrimSuffix(path.Base(strings.TrimRight(u.Path, "/")), ".git"); base != "" && base != "/" && base != "." {
			repoName = base
		}
	}
	return fmt.Sprintf("%s-%s.zip", repoName, safeFileToken(branch))
}

func safeFileToken(v string) string {
	v = strings.TrimSpace(v)
	v = strings.NewReplacer("/", "_", "\\", "_", ":", "_", "*", "_", "?", "_", "\"", "_", "<", "_", ">", "_", "|", "_").Replace(v)
	if v == "" {
		return "unknown"
	}
	return v
}
```
---

## `cli/internal/cli/experience.go`

```go
package cli

import (
	"flag"
	"fmt"
	"strings"
)

func runExperience(rt *Runtime, args []string) error {
	if len(args) == 0 || args[0] == "--help" || args[0] == "-h" || hasHelp(args[1:]) {
		experienceHelp()
		return nil
	}
	switch args[0] {
	case "search":
		return runExperienceSearch(rt, args[1:])
	case "upload":
		return runExperienceUpload(rt, args[1:])
	default:
		return fmt.Errorf("未知 experience 子命令: %s", args[0])
	}
}

func runExperienceSearch(rt *Runtime, args []string) error {
	fs := newFS("experience search")
	var query, caller, scene, source, userID, departments, products, searchField string
	var page, pageSize int
	fs.StringVar(&query, "query", "", "查询文本")
	fs.StringVar(&searchField, "search_field", "all", "检索字段，可选 all / title / summary / experience / rag_search_text，默认 all；支持逗号分隔多字段（如 title,summary），多字段时不能包含 all")
	fs.StringVar(&caller, "caller_id", "", "可选：校验登录调用者工号，不能覆盖会话身份")
	fs.StringVar(&scene, "scene", "ALL", "场景名称")
	fs.StringVar(&source, "source", "web", "请求来源")
	fs.StringVar(&userID, "user_id", "", "按贡献者工号过滤的经验，未指定则检索所有用户的经验")
	fs.StringVar(&departments, "departments", "", "部门名称，逗号分隔")
	fs.StringVar(&products, "products", "", "产品名称，逗号分隔")
	fs.IntVar(&page, "page", 1, "页码")
	fs.IntVar(&pageSize, "page_size", 5, "每页数量")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("query", query); err != nil {
		return err
	}
	if page <= 0 || pageSize <= 0 {
		return fmt.Errorf("--page / --page_size 必须为正整数")
	}
	caller, err := rt.callerID(caller)
	if err != nil {
		return err
	}
	scene = strings.TrimSpace(scene)
	if scene == "" {
		scene = "ALL"
	}
	source = strings.TrimSpace(source)
	if source == "" {
		source = "web"
	}
	searchField = strings.TrimSpace(searchField)
	if searchField == "" {
		searchField = "all"
	}
	body := map[string]interface{}{
		"user_id":      strings.TrimSpace(userID),
		"caller_id":    caller,
		"page":         page,
		"page_size":    pageSize,
		"source":       source,
		"title":        query,
		"search_field": searchField,
		"scene":        scene,
	}
	if departments != "" {
		body["dept"] = scalarOrArray(csvList(departments))
	}
	if products != "" {
		body["products"] = scalarOrArray(csvList(products))
	}
	resp, payload, err := rt.doJSON("POST", rt.ChatServer+"/experience/search", body, true)
	if err != nil {
		return emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return emitBackendErr(err, payload)
	}
	success(requestID(), payload)
	return nil
}

func runExperienceUpload(rt *Runtime, args []string) error {
	fs := newFS("experience upload")
	var scene, sceneID, title, summary, experience, docID, rag, productLine, pdu, productID, version, feature, caller string
	fs.StringVar(&scene, "scene", "", "场景名称")
	fs.StringVar(&sceneID, "scene_id", "", "场景 ID")
	fs.StringVar(&title, "title", "", "标题")
	fs.StringVar(&summary, "summary", "", "摘要")
	fs.StringVar(&experience, "experience", "", "经验内容")
	fs.StringVar(&docID, "doc_id", "", "文档 ID")
	fs.StringVar(&rag, "rag_search_text", "", "补充检索文本")
	fs.StringVar(&productLine, "product_line_name", "", "产品线名称")
	fs.StringVar(&pdu, "pdu_name", "", "PDU 名称")
	fs.StringVar(&productID, "product_id", "", "产品 ID")
	fs.StringVar(&version, "version_name", "", "版本")
	fs.StringVar(&feature, "feature", "", "特性")
	fs.StringVar(&caller, "caller_id", "", "可选：校验登录调用者工号，不能覆盖会话身份")
	if err := fs.Parse(args); err != nil {
		return err
	}
	for n, v := range map[string]string{"scene": scene, "scene_id": sceneID, "title": title, "summary": summary, "experience": experience} {
		if err := required(n, v); err != nil {
			return err
		}
	}
	uid, err := rt.callerID(caller)
	if err != nil {
		return err
	}
	// Preserve the upload API's existing author field. CLI --user_id is reserved for search filters.
	body := map[string]interface{}{"scene": scene, "scene_id": sceneID, "title": title, "summary": summary, "experience": experience, "user_id": uid}
	if docID != "" {
		body["doc_id"] = docID
	}
	if rag != "" {
		body["rag_search_text"] = rag
	}
	product := map[string]interface{}{}
	if productLine != "" {
		product["product_line_name"] = productLine
	}
	if pdu != "" {
		product["pdu_name"] = pdu
	}
	if productID != "" {
		product["product_id"] = productID
	}
	if version != "" {
		product["version_name"] = version
	}
	if feature != "" {
		product["feature"] = feature
	}
	if len(product) > 0 {
		body["product"] = product
	}
	resp, payload, err := rt.doJSON("POST", strings.TrimRight(rt.ChatServer, "/")+"/experience/experience_add", body, true)
	if err != nil {
		return emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return emitBackendErr(err, payload)
	}
	success(requestID(), payload)
	return nil
}

func scalarOrArray(v []string) interface{} {
	if len(v) == 1 {
		return v[0]
	}
	return v
}
func flagWasSet(fs *flag.FlagSet, name string) bool {
	found := false
	fs.Visit(func(f *flag.Flag) {
		if f.Name == name {
			found = true
		}
	})
	return found
}

func experienceHelp() {
	plainHelp(`用法:
  coreinsight-cli experience search --query <文本> [--search_field all|title|summary|experience|rag_search_text] [--user_id <工号>] [--caller_id <工号>] [--scene ALL] [--departments <部门,逗号分隔>] [--products <产品,逗号分隔>] [--page 1] [--page_size 5]
  coreinsight-cli experience upload --scene <场景> --scene_id <id> --title <标题> --summary <摘要> --experience <内容> [产品字段]

（需先执行 coreinsight-cli auth login --caller_id <工号> 建立会话）

检索时 caller_id 自动取登录会话；--caller_id 仅校验一致性，不能覆盖身份。
--user_id 指定时仅检索该贡献者的经验，未指定则检索所有用户的经验，不自动填登录工号。
--search_field 指定检索字段，默认 all（title/summary/experience/rag_search_text 四字段综合检索），
也可指定 title、summary、experience 或 rag_search_text 进行单字段检索，
或用逗号分隔指定多个字段（如 title,summary），多字段时不能包含 all。
--departments 按部门过滤（后端映射 product.pdu_name），--products 按产品名称过滤（映射 product.product_name），
两者可同时叠加过滤，多个值使用逗号分隔。
上传作者自动取会话 caller_id，并映射到后端既有 user_id 字段；上传不接受 --user_id。
`)
}

var _ = strings.TrimSpace
```

---

## `cli/internal/cli/http.go`

```go
package cli

import (
	"bytes"
	"crypto/tls"
	"encoding/json"
	"fmt"
	"io"
	"mime/multipart"
	"net/http"
	"net/url"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"time"
)

const defaultAuthServer = "https://login.huawei.com/login1"

// defaultMarketServer 是 agentcenter devUC 浏览器授权登录所在的市场域，
// 授权页 URL 申请和 token 轮询都挂在这个 baseURL 下。
const defaultMarketServer = "https://agent.huawei.com"

type Runtime struct {
	CoreInsightServer string
	ChatServer        string
	AuthServer        string
	MarketServer      string
	AICommunityServer string
	CoreHarnessServer string
	Timeout           time.Duration
	Debug             bool
	Session           *Session

	UsageReportTimeout time.Duration
}

func defaultRuntime() (*Runtime, error) {
	timeout := 120 * time.Second
	if v := os.Getenv("COREINSIGHT_TIMEOUT"); v != "" {
		n, err := strconv.Atoi(v)
		if err != nil || n <= 0 {
			return nil, fmt.Errorf("COREINSIGHT_TIMEOUT 必须是正整数秒")
		}
		timeout = time.Duration(n) * time.Second
	}
	s, err := loadSession()
	if err != nil {
		return nil, err
	}
	core := strings.TrimRight(envOr("COREINSIGHT_SERVER", "https://coreinsight.rnd.huawei.com"), "/")
	return &Runtime{
		CoreInsightServer: core,
		ChatServer:        strings.TrimRight(envOr("COREINSIGHT_CHAT_SERVER", core+"/chat"), "/"),
		AuthServer:        strings.TrimRight(envOr("COREINSIGHT_AUTH_SERVER", defaultAuthServer), "/"),
		MarketServer:      strings.TrimRight(envOr("COREINSIGHT_MARKET_SERVER", defaultMarketServer), "/"),
		AICommunityServer: strings.TrimRight(envOr("COREINSIGHT_AI_COMMUNITY_SERVER", "https://aicommunity.coreai.rnd.huawei.com"), "/"),
		CoreHarnessServer: strings.TrimRight(envOr("COREINSIGHT_CORE_HARNESS_SERVER", "http://coreharness.spec.rnd.huawei.com"), "/"),
		Timeout:           timeout,
		Debug:             false,
		Session:           s,

		UsageReportTimeout: usageReportTimeout(),
	}, nil
}

func envOr(k, def string) string {
	if v := strings.TrimSpace(os.Getenv(k)); v != "" {
		return v
	}
	return def
}

func (rt *Runtime) httpClient() *http.Client {
	transport := http.DefaultTransport.(*http.Transport).Clone()
	if transport.TLSClientConfig == nil {
		transport.TLSClientConfig = &tls.Config{}
	} else {
		transport.TLSClientConfig = transport.TLSClientConfig.Clone()
	}
	// Internal CoreInsight/AI Community endpoints may use certificates that are not
	// trusted by the local machine. Per CLI requirements, disable TLS verification
	// for every outbound HTTPS request made by this client.
	transport.TLSClientConfig.InsecureSkipVerify = true
	return &http.Client{Timeout: rt.Timeout, Transport: transport}
}

func (rt *Runtime) callerID(expected string) (string, error) {
	if expired, _ := rt.Session.expired(); expired {
		return "", fmt.Errorf("调用者身份需要有效登录会话，请执行 coreinsight-cli auth login --caller_id <工号>")
	}
	id := rt.Session.callerID()
	if id == "" {
		return "", fmt.Errorf("当前会话未绑定调用者工号，请执行 coreinsight-cli auth login --caller_id <工号>；--user_id 仅用于检索过滤")
	}
	if expected = strings.TrimSpace(expected); expected != "" && expected != id {
		return "", fmt.Errorf("--caller_id 与登录会话不一致；业务命令不能覆盖调用者身份，请重新登录绑定目标工号")
	}
	return id, nil
}

// addSessionAuth 给业务请求注入鉴权凭证：
// 优先用 devUC 浏览器登录拿到的 Token（X-Auth-Token 头，与 agentcenter/aimarket-sdk 一致）；
// 账号密码登录使用 Cookie 头；旧版 Cookie 会话文件仍兼容。
func (rt *Runtime) addSessionAuth(req *http.Request) {
	if rt.Session == nil {
		return
	}
	if expired, _ := rt.Session.expired(); expired {
		return
	}
	if rt.Session.Token != "" {
		req.Header.Set("X-Auth-Token", rt.Session.Token)
		return
	}
	if rt.Session.Cookie != "" {
		req.Header.Set("Cookie", rt.Session.Cookie)
	}
}

func (rt *Runtime) doJSON(method, fullURL string, body interface{}, withSession bool) (*http.Response, interface{}, error) {
	var reader io.Reader
	if body != nil {
		raw, err := json.Marshal(body)
		if err != nil {
			return nil, nil, err
		}
		reader = bytes.NewReader(raw)
		if rt.Debug {
			fmt.Fprintf(os.Stderr, "[debug] body: %s\n", raw)
		}
	}
	req, err := http.NewRequest(strings.ToUpper(method), fullURL, reader)
	if err != nil {
		return nil, nil, err
	}
	if body != nil {
		req.Header.Set("Content-Type", "application/json")
	}
	req.Header.Set("Accept", "application/json")
	if withSession {
		rt.addSessionAuth(req)
	}
	if rt.Debug {
		fmt.Fprintf(os.Stderr, "[debug] %s %s\n", req.Method, fullURL)
	}
	// A 301/302/303 must not silently turn an API POST into a GET.
	// Keep the login client's reference behavior unchanged.
	client := rt.httpClient()
	client.CheckRedirect = apiRedirectPolicy
	resp, err := client.Do(req)
	if err != nil {
		return nil, nil, requestError(req, err)
	}
	defer resp.Body.Close()
	raw, err := io.ReadAll(resp.Body)
	if err != nil {
		return resp, nil, requestError(req, err)
	}
	var payload interface{}
	if len(bytes.TrimSpace(raw)) == 0 {
		payload = nil
	} else if err := json.Unmarshal(raw, &payload); err != nil {
		payload = string(raw)
	}
	return resp, payload, nil
}

func (rt *Runtime) doMultipart(fullURL string, query url.Values, fileField, filePath string, withSession bool) (*http.Response, interface{}, error) {
	f, err := os.Open(filePath)
	if err != nil {
		return nil, nil, fmt.Errorf("打开文件失败: %w", err)
	}
	defer f.Close()

	var buf bytes.Buffer
	w := multipart.NewWriter(&buf)
	part, err := w.CreateFormFile(fileField, filepath.Base(filePath))
	if err != nil {
		return nil, nil, err
	}
	if _, err := io.Copy(part, f); err != nil {
		return nil, nil, err
	}
	if err := w.Close(); err != nil {
		return nil, nil, err
	}

	if len(query) > 0 {
		fullURL += "?" + query.Encode()
	}
	req, err := http.NewRequest(http.MethodPost, fullURL, &buf)
	if err != nil {
		return nil, nil, err
	}
	req.Header.Set("Content-Type", w.FormDataContentType())
	req.Header.Set("Accept", "application/json")
	if withSession {
		rt.addSessionAuth(req)
	}
	if rt.Debug {
		fmt.Fprintf(os.Stderr, "[debug] POST %s (multipart file=%s)\n", fullURL, filePath)
	}
	resp, err := rt.httpClient().Do(req)
	if err != nil {
		return nil, nil, err
	}
	defer resp.Body.Close()
	raw, err := io.ReadAll(resp.Body)
	if err != nil {
		return resp, nil, err
	}
	var payload interface{}
	if err := json.Unmarshal(raw, &payload); err != nil {
		payload = string(raw)
	}
	return resp, payload, nil
}

func backendOK(resp *http.Response, payload interface{}) error {
	if resp == nil {
		return fmt.Errorf("无 HTTP 响应")
	}
	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		return httpStatusError(resp)
	}
	if m, ok := payload.(map[string]interface{}); ok {
		if success, exists := m["success"].(bool); exists && !success {
			return fmt.Errorf("后端 success=false")
		}
		if raw, exists := m["code"]; exists {
			code := 0
			switch v := raw.(type) {
			case float64:
				code = int(v)
			case string:
				code, _ = strconv.Atoi(v)
			}
			if code != 0 && code != 200 {
				if msg, _ := m["msg"].(string); msg != "" {
					return fmt.Errorf("后端错误 %d: %s", code, msg)
				}
				return fmt.Errorf("后端错误 code=%d", code)
			}
		}
		if meta, ok := m["meta"].(map[string]interface{}); ok {
			if okv, exists := meta["success"].(bool); exists && !okv {
				msg, _ := meta["message"].(string)
				if msg == "" {
					msg = "meta.success=false"
				}
				return fmt.Errorf("后端错误: %s", msg)
			}
		}
	}
	return nil
}

func dataField(payload interface{}) interface{} {
	if m, ok := payload.(map[string]interface{}); ok {
		return m["data"]
	}
	return nil
}
```

---

## `cli/internal/cli/okf.go`

```go
package cli

import (
	"archive/zip"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"time"
)

// okfArchiveTimeout 为整仓归档下载预留的超时。归档由 CodeHub 服务端实时生成，
// 对大仓可能远超普通接口的默认超时，这里取一个不低于 10 分钟的下限。
const okfArchiveTimeout = 10 * time.Minute

func runOKF(rt *Runtime, args []string) error {
	if len(args) == 0 || args[0] == "--help" || args[0] == "-h" || hasHelp(args[1:]) {
		okfHelp()
		return nil
	}
	switch args[0] {
	case "get":
		return runOKFGet(rt, args[1:])
	case "infos":
		return runOKFInfos(rt, args[1:])
	default:
		return fmt.Errorf("未知 okf 子命令: %s", args[0])
	}
}

func okfHelp() {
	plainHelp(`coreinsight-cli okf - OKF 知识中心仓

用法:
  coreinsight-cli okf get --product <产品名称> [--output_path <目录>] [--need_raw true|false]
  coreinsight-cli okf infos [--status ready|all] [--format table|json]

参数:
  --product <name>       产品名称，对应 t_km_product_infos.product_name（必填）
  --output_path <dir>    输出根目录，默认当前工作目录
  --need_raw <bool>      是否落盘 .raw 文件，默认 true
  --status <all|ready>   okf infos 状态过滤，默认 all
  --format <table|json>  okf infos 输出格式，默认 table
`)
}

func runOKFGet(rt *Runtime, args []string) error {
	fs := newFS("okf get")
	var product, outputPath, needRaw string
	fs.StringVar(&product, "product", "", "产品名称")
	fs.StringVar(&outputPath, "output_path", "", "输出根目录")
	fs.StringVar(&needRaw, "need_raw", "true", "是否落盘 .raw 文件")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("product", product); err != nil {
		return err
	}
	needRawValue, err := strconv.ParseBool(strings.TrimSpace(needRaw))
	if err != nil {
		return fmt.Errorf("--need_raw 必须是 true 或 false")
	}
	product = strings.TrimSpace(product)
	dirName, err := safeDirName(product)
	if err != nil {
		return err
	}

	q := url.Values{}
	q.Set("product_name", product)
	resp, payload, err := rt.doJSON("GET", rt.ChatServer+"/knowledgeCenter/product/offering_id?"+q.Encode(), nil, true)
	if err != nil {
		return emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return emitBackendErr(err, payload)
	}
	data, _ := dataField(payload).(map[string]interface{})
	found, _ := data["found"].(bool)
	offeringIDs := stringList(data["offering_ids"])
	if !found || len(offeringIDs) == 0 {
		return emitBackendErr(fmt.Errorf("未找到产品 %q 对应的 offering_id", product), payload)
	}

	baseDir, err := resolveOutputDir(outputPath)
	if err != nil {
		return fmt.Errorf("准备输出目录失败: %w", err)
	}
	localDir := filepath.Join(baseDir, dirName)

	tmpDir, err := os.MkdirTemp("", "coreinsight-okf-*")
	if err != nil {
		return fmt.Errorf("创建临时目录失败: %w", err)
	}
	defer os.RemoveAll(tmpDir)

	seen := make(map[string]bool)
	groups := make([]okfOfferingGroup, 0, len(offeringIDs))
	totalOKFs := 0
	failed := make([]map[string]interface{}, 0)
	for _, offeringID := range offeringIDs {
		if seen[offeringID] {
			continue
		}
		seen[offeringID] = true
		okfs, err := listOKFs(rt, offeringID)
		if err != nil {
			failed = append(failed, map[string]interface{}{"offering_id": offeringID, "reason": err.Error()})
			continue
		}
		if len(okfs) == 0 {
			failed = append(failed, map[string]interface{}{"offering_id": offeringID, "reason": "该 offering 未绑定 OKF 仓"})
			continue
		}
		groups = append(groups, okfOfferingGroup{offeringID: offeringID, okfs: okfs})
		totalOKFs += len(okfs)
	}

	// 产品下只有一个 OKF 仓时保持 <product>/ 根目录以兼容旧产物结构；
	// 存在多个仓时为每仓分配独立子目录，避免同相对路径文件互相覆盖。
	subdirs := allocateOKFSubdirs(groups, totalOKFs > 1)

	offerings := make([]map[string]interface{}, 0, totalOKFs)
	for _, group := range groups {
		for _, okf := range group.okfs {
			if !strings.EqualFold(okf.Status, "ready") {
				failed = append(failed, map[string]interface{}{
					"offering_id": group.offeringID,
					"okf_id":      okf.ID,
					"reason":      fmt.Sprintf("OKF 状态为 %q，未就绪", okf.Status),
				})
				continue
			}
			targetDir := localDir
			if name, ok := subdirs[okf.ID]; ok {
				targetDir = filepath.Join(localDir, name)
			}
			zipPath := filepath.Join(tmpDir, okf.ID+".zip")
			if err := downloadArchive(rt, okf.ID, zipPath); err != nil {
				failed = append(failed, map[string]interface{}{
					"offering_id": group.offeringID,
					"okf_id":      okf.ID,
					"reason":      err.Error(),
				})
				continue
			}
			count, extractErr := extractArchive(zipPath, targetDir, needRawValue)
			_ = os.Remove(zipPath)
			if extractErr != nil || count == 0 {
				reason := "解压失败或仓库为空"
				if extractErr != nil {
					reason = extractErr.Error()
				}
				failed = append(failed, map[string]interface{}{
					"offering_id": group.offeringID,
					"okf_id":      okf.ID,
					"reason":      reason,
				})
				continue
			}
			offerings = append(offerings, map[string]interface{}{
				"offering_id": group.offeringID,
				"okf_id":      okf.ID,
				"project_id":  okf.ProjectID,
				"branch":      okf.Branch,
				"file_count":  count,
				"local_dir":   targetDir,
			})
		}
	}

	if len(offerings) == 0 {
		return emitBackendErr(fmt.Errorf("产品 %q 的 OKF 仓全部拉取失败", product), map[string]interface{}{"failed": failed})
	}
	success(requestID(), map[string]interface{}{
		"product_name": product,
		"output_path":  localDir,
		"offerings":    offerings,
		"failed":       failed,
	})
	return nil
}

// okfInfo 是 /okf/list 返回的精简视图，仅保留拉取归档所需字段。
type okfInfo struct {
	ID        string
	RepoName  string
	Branch    string
	ProjectID string
	Status    string
}

type okfOfferingGroup struct {
	offeringID string
	okfs       []okfInfo
}

// allocateOKFSubdirs 为多仓场景分配产品目录下的唯一子目录名；
// 单仓（multi=false）返回 nil，维持解压到 <product>/ 的原有结构。
func allocateOKFSubdirs(groups []okfOfferingGroup, multi bool) map[string]string {
	if !multi {
		return nil
	}
	dirs := make(map[string]string)
	used := make(map[string]bool)
	for _, group := range groups {
		for _, okf := range group.okfs {
			name := strings.TrimSpace(okf.RepoName)
			if safe, err := safeDirName(name); err == nil {
				name = safe
			} else {
				name = okf.ID
			}
			if used[name] {
				name = name + "-" + okf.ID
			}
			used[name] = true
			dirs[okf.ID] = name
		}
	}
	return dirs
}

func listOKFs(rt *Runtime, offeringID string) ([]okfInfo, error) {
	q := url.Values{}
	q.Set("offering_id", offeringID)
	resp, payload, err := rt.doJSON("GET", rt.ChatServer+"/knowledgeCenter/okf/list?"+q.Encode(), nil, true)
	if err != nil {
		return nil, err
	}
	if err := backendOK(resp, payload); err != nil {
		return nil, err
	}
	data := dataField(payload)
	raw, ok := data.([]interface{})
	if !ok {
		return nil, fmt.Errorf("okf/list 返回 data 格式异常: %T", data)
	}
	out := make([]okfInfo, 0, len(raw))
	for _, item := range raw {
		m, _ := item.(map[string]interface{})
		if m == nil {
			continue
		}
		id := strings.TrimSpace(scalarString(m["id"]))
		if id == "" {
			continue
		}
		out = append(out, okfInfo{
			ID:        id,
			RepoName:  strings.TrimSpace(scalarString(m["repo_name"])),
			Branch:    strings.TrimSpace(scalarString(m["branch"])),
			ProjectID: strings.TrimSpace(scalarString(m["project_id"])),
			Status:    strings.TrimSpace(scalarString(m["status"])),
		})
	}
	return out, nil
}

// downloadArchive 流式下载整仓 zip 到本地临时文件，避免逐文件请求带来的 N+1 往返。
func downloadArchive(rt *Runtime, okfID, dst string) error {
	endpoint := fmt.Sprintf("%s/knowledgeCenter/okf/%s/archive",
		strings.TrimRight(rt.ChatServer, "/"), url.PathEscape(okfID))
	req, err := http.NewRequest(http.MethodGet, endpoint, nil)
	if err != nil {
		return err
	}
	rt.addSessionAuth(req)
	client := rt.httpClient()
	if client.Timeout < okfArchiveTimeout {
		client.Timeout = okfArchiveTimeout
	}
	resp, err := client.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		body, _ := io.ReadAll(io.LimitReader(resp.Body, 4096))
		return fmt.Errorf("OKF 归档下载失败: HTTP %d: %s", resp.StatusCode, strings.TrimSpace(string(body)))
	}
	f, err := os.Create(dst)
	if err != nil {
		return err
	}
	if _, err := io.Copy(f, resp.Body); err != nil {
		_ = f.Close()
		return err
	}
	return f.Close()
}

// extractArchive 解压整仓 zip 到 localDir，按 needRaw 过滤 .raw 目录，并防止 zip slip。
func extractArchive(zipPath, localDir string, needRaw bool) (int, error) {
	zr, err := zip.OpenReader(zipPath)
	if err != nil {
		return 0, fmt.Errorf("打开归档失败: %w", err)
	}
	defer zr.Close()
	prefix := archiveRootPrefix(zr.File)
	count := 0
	for _, f := range zr.File {
		if f.FileInfo().IsDir() {
			continue
		}
		rel := strings.TrimPrefix(f.Name, prefix)
		rel = strings.TrimPrefix(rel, "/")
		if rel == "" {
			continue
		}
		if !needRaw && isRawPath(rel) {
			continue
		}
		dst, ok := safeJoin(localDir, rel)
		if !ok {
			continue
		}
		if err := copyZipEntry(f, dst); err != nil {
			return count, err
		}
		count++
	}
	return count, nil
}

// archiveRootPrefix 探测 CodeHub/GitLab 归档的公共顶层目录（形如 "<repo>-<ref>/"）。
// 仅当所有文件共享同一首段时才剥离，避免误删仓库根下的同名文件。
func archiveRootPrefix(files []*zip.File) string {
	prefix := ""
	for _, f := range files {
		if f.FileInfo().IsDir() {
			continue
		}
		name := strings.TrimPrefix(filepath.ToSlash(f.Name), "./")
		idx := strings.Index(name, "/")
		if idx <= 0 {
			return ""
		}
		seg := name[:idx]
		if prefix == "" {
			prefix = seg
		} else if prefix != seg {
			return ""
		}
	}
	if prefix == "" {
		return ""
	}
	return prefix + "/"
}

// safeJoin 将归档内相对路径拼到 base，并拒绝越界（zip slip）路径。
func safeJoin(base, rel string) (string, bool) {
	dst := filepath.Join(base, filepath.FromSlash(rel))
	relPath, err := filepath.Rel(filepath.Clean(base), filepath.Clean(dst))
	if err != nil || relPath == ".." || filepath.IsAbs(relPath) ||
		strings.HasPrefix(relPath, ".."+string(os.PathSeparator)) {
		return "", false
	}
	return dst, true
}

func copyZipEntry(f *zip.File, dst string) error {
	if err := os.MkdirAll(filepath.Dir(dst), 0o755); err != nil {
		return err
	}
	rc, err := f.Open()
	if err != nil {
		return err
	}
	defer rc.Close()
	out, err := os.OpenFile(dst, os.O_CREATE|os.O_TRUNC|os.O_WRONLY, 0o644)
	if err != nil {
		return err
	}
	if _, err := io.Copy(out, rc); err != nil {
		_ = out.Close()
		return err
	}
	return out.Close()
}

func runOKFInfos(rt *Runtime, args []string) error {
	fs := newFS("okf infos")
	var status, format string
	fs.StringVar(&status, "status", "all", "OKF 状态过滤")
	fs.StringVar(&format, "format", "table", "输出格式")
	if err := fs.Parse(args); err != nil {
		return err
	}
	q := url.Values{}
	q.Set("status", status)
	resp, payload, err := rt.doJSON("GET", rt.ChatServer+"/knowledgeCenter/okf/infos?"+q.Encode(), nil, true)
	if err != nil {
		return emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return emitBackendErr(err, payload)
	}
	data, _ := dataField(payload).(map[string]interface{})
	if data == nil {
		data = map[string]interface{}{"total": 0, "items": []interface{}{}}
	}
	if strings.EqualFold(format, "json") {
		success(requestID(), data)
		return nil
	}
	items, _ := data["items"].([]interface{})
	rows := make([][]string, 0, len(items))
	for _, item := range items {
		m, _ := item.(map[string]interface{})
		rows = append(rows, []string{
			scalarString(m["product_name"]),
			scalarString(m["offering_id"]),
			scalarString(m["repo_url"]),
			scalarString(m["branch"]),
		})
	}
	printTable([]string{"PRODUCT_NAME", "OFFERING_ID", "REPO_URL", "BRANCH"}, rows)
	return nil
}

func safeDirName(name string) (string, error) {
	name = strings.TrimSpace(name)
	name = strings.NewReplacer("/", "_", "\\", "_").Replace(name)
	name = filepath.Base(name)
	if name == "" || name == "." || name == ".." {
		return "", fmt.Errorf("非法的产品名称: %q", name)
	}
	return name, nil
}

func stringList(v interface{}) []string {
	raw, ok := v.([]interface{})
	if !ok {
		return nil
	}
	out := make([]string, 0, len(raw))
	for _, item := range raw {
		if s := strings.TrimSpace(scalarString(item)); s != "" {
			out = append(out, s)
		}
	}
	return out
}

func isRawPath(path string) bool {
	path = strings.TrimPrefix(filepath.ToSlash(path), "/")
	return path == ".raw" || strings.HasPrefix(path, ".raw/") || strings.Contains(path, "/.raw/")
}
```

---

## `cli/internal/cli/output.go`

```go
package cli

import (
	"crypto/rand"
	"encoding/hex"
	"encoding/json"
	"fmt"
	"os"
	"strings"
)

const (
	codeInvalidParams   = -32602
	codeInternalError   = -32603
	codeBackendError    = -32000
	codeUnauthenticated = -32002
)

type rpcError struct {
	Code    int         `json:"code"`
	Message string      `json:"message"`
	Data    interface{} `json:"data,omitempty"`
}
type rpcResponse struct {
	JSONRPC string      `json:"jsonrpc"`
	Result  interface{} `json:"result,omitempty"`
	Error   *rpcError   `json:"error,omitempty"`
	ID      string      `json:"id"`
}

func requestID() string {
	b := make([]byte, 4)
	if _, err := rand.Read(b); err != nil {
		return "req-0"
	}
	return "req-" + hex.EncodeToString(b)
}
func emit(v rpcResponse) {
	v.JSONRPC = "2.0"
	enc := json.NewEncoder(os.Stdout)
	enc.SetEscapeHTML(false)
	enc.SetIndent("", "  ")
	_ = enc.Encode(v)
}
func success(id string, result interface{}) { emit(rpcResponse{ID: id, Result: result}) }
func failure(id string, code int, message string, data interface{}) {
	emit(rpcResponse{ID: id, Error: &rpcError{Code: code, Message: message, Data: data}})
}
func plainHelp(format string, args ...interface{}) { fmt.Fprintf(os.Stdout, format, args...) }

// printTable 以两空格分隔输出对齐的文本表格。
func printTable(headers []string, rows [][]string) {
	widths := make([]int, len(headers))
	for i, h := range headers {
		widths[i] = len(h)
	}
	for _, row := range rows {
		for i, cell := range row {
			if i < len(widths) && len(cell) > widths[i] {
				widths[i] = len(cell)
			}
		}
	}
	printRow := func(cells []string) {
		var b strings.Builder
		for i := range headers {
			if i > 0 {
				b.WriteString("  ")
			}
			cell := ""
			if i < len(cells) {
				cell = cells[i]
			}
			b.WriteString(cell)
			if i < len(headers)-1 {
				b.WriteString(strings.Repeat(" ", widths[i]-len(cell)))
			}
		}
		fmt.Println(b.String())
	}
	printRow(headers)
	for _, row := range rows {
		printRow(row)
	}
}
```
---

## `cli/internal/cli/prompt.go`

```go
package cli

import (
	"bufio"
	"fmt"
	"os"
	"strings"
)

func promptUsername() (string, error) {
	fmt.Fprint(os.Stderr, "域账号用户名: ")
	username, err := bufio.NewReader(os.Stdin).ReadString('\n')
	if err != nil {
		return "", fmt.Errorf("读取用户名失败，请使用 --username")
	}
	return strings.TrimSpace(username), nil
}

func promptPassword() (string, error) {
	if !stdinIsTerminal() {
		return "", fmt.Errorf("当前输入不是交互终端，请使用 --password-stdin")
	}
	fmt.Fprint(os.Stderr, "密码（输入不回显）: ")
	password, ok := readPasswordNoEcho()
	fmt.Fprintln(os.Stderr)
	if !ok {
		return "", fmt.Errorf("无法安全读取密码，请改用 --password-stdin")
	}
	return password, nil
}
```

---

## `cli/internal/cli/prompt_unix.go`

```go
//go:build !windows

package cli

import (
	"bufio"
	"os"
	"os/exec"
	"strings"
	"syscall"
)

func stdinIsTerminal() bool {
	fi, err := os.Stdin.Stat()
	if err != nil || fi.Mode()&os.ModeCharDevice == 0 {
		return false
	}
	stdinStat, ok := fi.Sys().(*syscall.Stat_t)
	if !ok {
		return true
	}
	nullFi, err := os.Stat(os.DevNull)
	if err != nil {
		return true
	}
	nullStat, ok := nullFi.Sys().(*syscall.Stat_t)
	if !ok {
		return true
	}
	return stdinStat.Rdev != nullStat.Rdev
}
func readPasswordNoEcho() (string, bool) {
	stateCommand := exec.Command("stty", "-g")
	stateCommand.Stdin = os.Stdin
	state, err := stateCommand.Output()
	if err != nil {
		return "", false
	}
	if err := sttyEcho(false); err != nil {
		return "", false
	}
	defer func() {
		restore := exec.Command("stty", strings.TrimSpace(string(state)))
		restore.Stdin = os.Stdin
		_ = restore.Run()
	}()
	line, err := bufio.NewReader(os.Stdin).ReadString('\n')
	if err != nil && line == "" {
		return "", false
	}
	return strings.TrimRight(line, "\r\n"), true
}
func sttyEcho(on bool) error {
	arg := "-echo"
	if on {
		arg = "echo"
	}
	cmd := exec.Command("stty", arg)
	cmd.Stdin = os.Stdin
	return cmd.Run()
}
```

---

## `cli/internal/cli/prompt_windows.go`

```go
//go:build windows

package cli

import (
	"bufio"
	"os"
	"strings"
	"syscall"
	"unsafe"
)

var (
	kernel32           = syscall.NewLazyDLL("kernel32.dll")
	procGetConsoleMode = kernel32.NewProc("GetConsoleMode")
	procSetConsoleMode = kernel32.NewProc("SetConsoleMode")
)

const enableEchoInput = 0x0004

func stdinIsTerminal() bool {
	var mode uint32
	r, _, _ := procGetConsoleMode.Call(uintptr(syscall.Handle(os.Stdin.Fd())), uintptr(unsafe.Pointer(&mode)))
	return r != 0
}
func readPasswordNoEcho() (string, bool) {
	handle := syscall.Handle(os.Stdin.Fd())
	var mode uint32
	if r, _, _ := procGetConsoleMode.Call(uintptr(handle), uintptr(unsafe.Pointer(&mode))); r == 0 {
		return "", false
	}
	if r, _, _ := procSetConsoleMode.Call(uintptr(handle), uintptr(mode&^enableEchoInput)); r == 0 {
		return "", false
	}
	defer procSetConsoleMode.Call(uintptr(handle), uintptr(mode))
	line, err := bufio.NewReader(os.Stdin).ReadString('\n')
	if err != nil && line == "" {
		return "", false
	}
	return strings.TrimRight(line, "\r\n"), true
}
```

---

## `cli/internal/cli/qa.go`

```go
package cli

import (
	"flag"
	"fmt"
)

func runRAG(rt *Runtime, args []string) error {
	fs := flag.NewFlagSet("rag", flag.ContinueOnError)
	fs.SetOutput(discardWriter{})
	var query, kb, products, departments, scenes, promptTemplate, userID, caller string
	var qaMode, retrieveMode bool
	fs.StringVar(&query, "query", "", "原始问题")
	fs.StringVar(&kb, "kb_sns", "", "知识库 ID，逗号分隔")
	fs.StringVar(&products, "products", "", "产品名称，逗号分隔")
	fs.StringVar(&departments, "departments", "", "部门名称，逗号分隔")
	fs.StringVar(&scenes, "scenes", "", "场景名称，逗号分隔")
	fs.StringVar(&promptTemplate, "prompt_template", "", "prompt 模板名称，仅问答模式使用")
	// --user_id 已隐藏：仅为兼容旧脚本保留解析，值会被忽略，身份统一取登录会话。
	fs.StringVar(&userID, "user_id", "", "已隐藏：仅为兼容旧脚本保留，值会被忽略；调用者身份取登录会话")
	fs.StringVar(&caller, "caller_id", "", "可选：校验登录调用者工号，不能覆盖会话身份")
	fs.BoolVar(&qaMode, "qa", false, "问答模式（与 --retrieve 二选一，必选其一）")
	fs.BoolVar(&retrieveMode, "retrieve", false, "纯检索模式（与 --qa 二选一，必选其一）")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("query", query); err != nil {
		return err
	}
	if qaMode && retrieveMode {
		return fmt.Errorf("--qa 与 --retrieve 不能同时使用")
	}
	if !qaMode && !retrieveMode {
		return fmt.Errorf("请指定模式：--qa（问答）或 --retrieve（纯检索）")
	}
	retrieve := retrieveMode
	key, vals, err := routePayload(kb, products, departments, scenes)
	if err != nil {
		return err
	}
	caller, err = rt.callerID(caller)
	if err != nil {
		return err
	}
	// rag 接口只接受 user_id，且该字段承载的是调用者身份（用于统计/经验检索的
	// caller_id），并不支持按用户过滤。身份统一取登录会话；旧脚本传入的
	// --user_id 仍可解析但值被忽略，不能用于过滤或覆盖身份。
	body := map[string]interface{}{"user_id": caller, key: vals}
	path := "/app/support/app/chat"
	if retrieve {
		body["question"] = query
		path = "/app/support/app/retrieve"
	} else {
		body["content"] = query
		body["stream_flag"] = false
		if promptTemplate != "" {
			body["prompt_template"] = promptTemplate
		}
	}
	id := requestID()
	resp, payload, err := rt.doJSON("POST", rt.ChatServer+path, body, true)
	if err != nil {
		failure(id, codeInternalError, "Request Failed", err.Error())
		return errHandled
	}
	if err := backendOK(resp, payload); err != nil {
		failure(id, codeBackendError, err.Error(), payload)
		return errHandled
	}
	success(id, payload)
	return nil
}

func ragHelp() {
	plainHelp(`用法:
  coreinsight-cli rag --qa|--retrieve --query <问题> (--kb_sns <ids> | --products <names> | --departments <names> | --scenes <names>) [--prompt_template <name>]

（需先执行 coreinsight-cli auth login --caller_id <工号> 建立会话）

模式（必选其一）:
  --qa        问答模式，请求 /app/support/app/chat
  --retrieve  纯检索模式，请求 /app/support/app/retrieve
              --qa 与 --retrieve 互斥，同时指定报错

四类路由参数必须且只能选择一个，多个值使用逗号分隔。
调用者身份统一取登录会话，无需再传用户工号。
--user_id 已隐藏（仅为兼容旧脚本保留解析，值会被忽略，不能改变身份）；
--caller_id 只校验一致性，不能覆盖身份。
rag 接口的 user_id 字段承载调用者身份（后端用于统计/经验检索的 caller_id），
接口不支持按用户过滤；如需按贡献者过滤经验，请使用 experience search --user_id。
`)
}
```

---

## `cli/internal/cli/request_diagnostics.go`

```go
package cli

import (
	"errors"
	"fmt"
	"net"
	"net/http"
	"net/url"
)

// Do not retry writes or guess another endpoint after a failed request.
func apiRedirectPolicy(req *http.Request, via []*http.Request) error {
	if len(via) >= 10 {
		return fmt.Errorf("stopped after 10 redirects")
	}
	if len(via) > 0 && req.Method != via[0].Method {
		return http.ErrUseLastResponse
	}
	return nil
}

func requestError(req *http.Request, err error) error {
	kind := "请求失败"
	var dns *net.DNSError
	var op *net.OpError
	var network net.Error
	switch {
	case errors.As(err, &dns):
		kind = "DNS 解析失败，请检查内网 DNS/VPN"
	case errors.As(err, &op) && op.Op == "dial":
		kind = "连接失败，请检查服务地址、端口、代理和内网/VPN"
	case errors.As(err, &network) && network.Timeout():
		kind = "请求超时，可能发生在连接或等待响应阶段；请检查服务地址、代理和后端耗时"
	}
	return fmt.Errorf("%s %s: %s: %w", req.Method, diagnosticURL(req.URL), kind, err)
}

func diagnosticURL(u *url.URL) string {
	if u == nil {
		return ""
	}
	copy := *u
	copy.User = nil
	copy.RawQuery = ""
	copy.ForceQuery = false
	copy.Fragment = ""
	return copy.String()
}

func httpStatusError(resp *http.Response) error {
	request := ""
	if resp.Request != nil {
		request = resp.Request.Method + " " + diagnosticURL(resp.Request.URL) + ": "
	}
	detail := ""
	if resp.StatusCode == http.StatusMethodNotAllowed {
		detail = "; 请核对服务基址、网关前缀和接口路由，405 本身不能证明后端禁止上传"
		if allow := resp.Header.Get("Allow"); allow != "" {
			detail += "; Allow=" + allow
		}
	}
	if resp.StatusCode >= 300 && resp.StatusCode < 400 {
		detail = "; API 重定向未跟随，请直接配置最终接口的服务基址"
		if location, err := resp.Location(); err == nil {
			detail += "; Location=" + diagnosticURL(location)
		}
	}
	return fmt.Errorf("%sHTTP %s%s", request, resp.Status, detail)
}
```

---

## `cli/internal/cli/run.go`

```go
package cli

import (
	"errors"
	"flag"
	"fmt"
	"os"
	"strings"
	"time"
)

var errHandled = errors.New("handled")

type discardWriter struct{}

func (discardWriter) Write(p []byte) (int, error) { return len(p), nil }
func newFS(name string) *flag.FlagSet {
	fs := flag.NewFlagSet(name, flag.ContinueOnError)
	fs.SetOutput(discardWriter{})
	return fs
}
func Run(args []string) int {
	rt, err := defaultRuntime()
	if err != nil {
		failure(requestID(), codeInternalError, "Runtime Error", err.Error())
		return 1
	}
	args, err = parseGlobals(rt, args)
	if err != nil {
		failure(requestID(), codeInvalidParams, "Invalid Params", err.Error())
		return 1
	}
	// 命令使用统计异步上报；失败静默降级，最多等待 UsageReportTimeout。
	usageDone := rt.startUsageReport(usageCommandName(args), args)
	defer rt.waitUsageReport(usageDone)
	if len(args) == 0 || args[0] == "--help" || args[0] == "-h" || args[0] == "help" {
		rootHelp()
		return 0
	}
	var runErr error
	switch args[0] {
	case "auth":
		runErr = runAuth(rt, args[1:])
	case "rag":
		if hasHelp(args[1:]) {
			ragHelp()
			return 0
		}
		if err := requireAuthenticated(rt, "rag"); err != nil {
			return 3
		}
		runErr = runRAG(rt, args[1:])
	case "skill":
		if !hasHelp(args[1:]) && len(args[1:]) > 0 {
			if err := requireAuthenticated(rt, "skill"); err != nil {
				return 3
			}
		}
		runErr = runSkill(rt, args[1:])
	case "experience":
		if !hasHelp(args[1:]) && len(args[1:]) > 0 {
			if err := requireAuthenticated(rt, "experience"); err != nil {
				return 3
			}
		}
		runErr = runExperience(rt, args[1:])
	case "okf":
		if !hasHelp(args[1:]) && len(args[1:]) > 0 {
			if err := requireAuthenticated(rt, "okf"); err != nil {
				return 3
			}
		}
		runErr = runOKF(rt, args[1:])
	case "codespec":
		if !hasHelp(args[1:]) && len(args[1:]) > 0 {
			if err := requireAuthenticated(rt, "codespec"); err != nil {
				return 3
			}
		}
		runErr = runCodespec(rt, args[1:])
	case "version":
		success(requestID(), currentBuildVersion())
		return 0
	default:
		runErr = fmt.Errorf("未知命令: %s", args[0])
	}
	if runErr == nil {
		return 0
	}
	if errors.Is(runErr, errUnauthenticated) {
		return 3
	}
	if errors.Is(runErr, errHandled) {
		return 1
	}
	failure(requestID(), codeInvalidParams, "Invalid Params", runErr.Error())
	return 1
}

// requireAuthenticated 校验本地登录会话：所有业务命令必须先执行
// coreinsight-cli auth login，否则返回 errUnauthenticated（映射退出码 3）。
func requireAuthenticated(rt *Runtime, command string) error {
	if rt.Session == nil {
		failure(requestID(), codeUnauthenticated, "Not Authenticated", map[string]interface{}{
			"authenticated": false, "reason": "no_session", "command": command,
			"session_file": sessionFile(),
			"hint":         "请执行: coreinsight-cli auth login --caller_id <工号>（浏览器授权登录）",
		})
		return errUnauthenticated
	}
	if expired, reason := rt.Session.expired(); expired {
		failure(requestID(), codeUnauthenticated, "Session Invalid", map[string]interface{}{
			"authenticated": false, "reason": reason, "command": command,
			"username": rt.Session.Username, "saved_at": rt.Session.SavedAt,
			"expires_at": nullable(rt.Session.ExpiresAt), "session_file": sessionFile(),
			"hint": "本地会话无效或已过期，请重新执行: coreinsight-cli auth login --caller_id <工号>（浏览器授权登录）",
		})
		return errUnauthenticated
	}
	return nil
}
func parseGlobals(rt *Runtime, args []string) ([]string, error) {
	out := make([]string, 0, len(args))
	serverChanged := false
	chatChanged := false
	for i := 0; i < len(args); i++ {
		a := args[i]
		take := func() (string, error) {
			if i+1 >= len(args) {
				return "", fmt.Errorf("%s 缺少值", a)
			}
			i++
			return args[i], nil
		}
		// Login values may themselves look like global flags. Keep them literal.
		if len(out) >= 2 && out[0] == "auth" && out[1] == "login" {
			switch a {
			case "--username", "-username", "-u", "--u", "--password", "-password", "-p", "--p", "--caller_id", "-caller_id", "--method", "-method", "--body", "-body", "--body-file", "-body-file":
				v, e := take()
				if e != nil {
					return nil, e
				}
				out = append(out, a, v)
				continue
			}
		}
		switch a {
		case "--server":
			v, e := take()
			if e != nil {
				return nil, e
			}
			rt.CoreInsightServer = strings.TrimRight(v, "/")
			// Keep auth --server override semantics compatible with czb1/cli:
			// auth login uses the same explicitly supplied server when --server is set.
			rt.AuthServer = strings.TrimRight(v, "/")
			serverChanged = true
		case "--chat-server":
			v, e := take()
			if e != nil {
				return nil, e
			}
			rt.ChatServer = strings.TrimRight(v, "/")
			chatChanged = true
		case "--auth-server":
			v, e := take()
			if e != nil {
				return nil, e
			}
			rt.AuthServer = strings.TrimRight(v, "/")
		case "--market-server":
			v, e := take()
			if e != nil {
				return nil, e
			}
			rt.MarketServer = strings.TrimRight(v, "/")
		case "--ai-community-server":
			v, e := take()
			if e != nil {
				return nil, e
			}
			rt.AICommunityServer = strings.TrimRight(v, "/")
		case "--core-harness-server":
			v, e := take()
			if e != nil {
				return nil, e
			}
			rt.CoreHarnessServer = strings.TrimRight(v, "/")
		case "--timeout":
			v, e := take()
			if e != nil {
				return nil, e
			}
			// After auth login, --timeout belongs to the authorization polling
			// deadline. A timeout before the command remains an HTTP timeout.
			if len(out) >= 2 && out[0] == "auth" && out[1] == "login" {
				out = append(out, a, v)
				continue
			}
			var n int
			if _, e = fmt.Sscanf(v, "%d", &n); e != nil || n <= 0 {
				return nil, fmt.Errorf("--timeout 必须是正整数秒")
			}
			rt.Timeout = time.Duration(n) * time.Second
		case "--debug":
			rt.Debug = true
		default:
			out = append(out, a)
		}
	}
	if serverChanged && !chatChanged && os.Getenv("COREINSIGHT_CHAT_SERVER") == "" {
		rt.ChatServer = rt.CoreInsightServer + "/chat"
	}
	return out, nil
}
func hasHelp(args []string) bool {
	for _, a := range args {
		if a == "--help" || a == "-h" {
			return true
		}
	}
	return false
}
func nullable(v string) interface{} {
	if v == "" {
		return nil
	}
	return v
}
func emitReqErr(err error) error {
	failure(requestID(), codeInternalError, "Request Failed", err.Error())
	return errHandled
}
func emitBackendErr(err error, payload interface{}) error {
	failure(requestID(), codeBackendError, err.Error(), payload)
	return errHandled
}
func rootHelp() {
	plainHelp(`coreinsight-cli - Core Insight AI 友好命令行工具

用法:
  coreinsight-cli [全局参数] <命令> [参数]

命令:
  auth login|logout|status   登录与本地会话
  rag                         知识问答 / 检索（--qa|--retrieve）
  skill ...                  Skill 场景/检索/下载/上传
  experience ...             经验检索/上传
  okf get|infos              OKF 知识中心仓拉取/查询
  codespec infos|get         代码仓 spec 文档查询/下载
  version                    版本信息

注: rag / skill / experience 业务命令必须先执行 auth login，否则返回
    code -32002（Not Authenticated），退出码 3；--help 不受此限制。

全局参数:
  --server <url>              Core Insight 地址；对 auth 也作为登录 server 覆盖
  --chat-server <url>         Chat 地址，供问答和经验等接口使用（默认 <server>/chat）
  --auth-server <url>         账号密码登录基址（默认 https://login.huawei.com/login1）
  --market-server <url>       市场服务地址（devUC 浏览器授权登录，默认 https://agent.huawei.com）
  --ai-community-server <url> AI Community 地址
  --core-harness-server <url> Core Harness 地址
  --timeout <seconds>         请求超时
  --debug                     调试日志写 stderr

所有业务输出采用 JSON-RPC 2.0；stdout 适合脚本/Agent 消费。
`)
}
```

---

## `cli/internal/cli/session.go`

```go
package cli

import (
	"encoding/json"
	"fmt"
	"os"
	"path/filepath"
	"strings"
	"time"
)

const sessionFileName = "session.json"

type Session struct {
	// Token 是 devUC 浏览器授权登录拿到的凭证，业务请求通过 X-Auth-Token 头发送。
	Token string `json:"token,omitempty"`
	// Cookie 是账号密码登录返回的凭证，也兼容旧版 Cookie 会话。
	Cookie string `json:"cookie,omitempty"`
	// CallerID is bound at login (browser input or password username), never a search filter.
	CallerID  string `json:"caller_id,omitempty"`
	Username  string `json:"username,omitempty"`
	Server    string `json:"server,omitempty"`
	Market    string `json:"market,omitempty"`
	SavedAt   string `json:"saved_at"`
	ExpiresAt string `json:"expires_at,omitempty"`
}

// callerID preserves the identity from legacy password/Cookie sessions only.
// Token-only sessions from older releases must bind an identity on a new login.
func (s *Session) callerID() string {
	if s == nil {
		return ""
	}
	if id := strings.TrimSpace(s.CallerID); id != "" {
		return id
	}
	if s.Token == "" && s.Cookie != "" {
		return strings.TrimSpace(s.Username)
	}
	return ""
}

func sessionDir() (string, error) {
	home, err := os.UserHomeDir()
	if err != nil {
		return "", err
	}
	return filepath.Join(home, ".coreinsight-cli"), nil
}
func sessionFile() string {
	d, err := sessionDir()
	if err != nil {
		return "~/.coreinsight-cli/" + sessionFileName
	}
	return filepath.Join(d, sessionFileName)
}
func saveSession(s *Session) error {
	d, err := sessionDir()
	if err != nil {
		return fmt.Errorf("无法确定用户主目录: %w", err)
	}
	if err := os.MkdirAll(d, 0o700); err != nil {
		return fmt.Errorf("创建会话目录失败: %w", err)
	}
	if s.SavedAt == "" {
		s.SavedAt = time.Now().Format(time.RFC3339)
	}
	raw, err := json.MarshalIndent(s, "", "  ")
	if err != nil {
		return err
	}
	return os.WriteFile(filepath.Join(d, sessionFileName), raw, 0o600)
}
func loadSession() (*Session, error) {
	p := sessionFile()
	raw, err := os.ReadFile(p)
	if err != nil {
		if os.IsNotExist(err) {
			return nil, nil
		}
		return nil, err
	}
	var s Session
	if err := json.Unmarshal(raw, &s); err != nil {
		return nil, fmt.Errorf("会话文件损坏: %w", err)
	}
	if s.Cookie == "" && s.Token == "" {
		return nil, nil
	}
	return &s, nil
}
func clearSession() (bool, error) {
	p := sessionFile()
	if err := os.Remove(p); err != nil {
		if os.IsNotExist(err) {
			return false, nil
		}
		return false, err
	}
	return true, nil
}
func (s *Session) expired() (bool, string) {
	if s == nil {
		return true, "no_session"
	}
	if s.Token != "" && !validBearerToken(s.Token) {
		return true, "invalid_token"
	}
	if s.Token == "" && strings.TrimSpace(s.Cookie) == "" {
		return true, "no_credentials"
	}
	if s.ExpiresAt == "" {
		return false, ""
	}
	t, err := time.Parse(time.RFC3339, s.ExpiresAt)
	if err != nil {
		return true, "invalid_expiry"
	}
	if time.Now().After(t) {
		return true, "cookie_expired"
	}
	return false, ""
}
func (s *Session) ageSeconds() int64 {
	if s == nil {
		return -1
	}
	t, err := time.Parse(time.RFC3339, s.SavedAt)
	if err != nil {
		return -1
	}
	return int64(time.Since(t).Seconds())
}
func maskedCookie(cookie string) string {
	var parts []string
	for _, part := range strings.Split(cookie, ";") {
		part = strings.TrimSpace(part)
		if part == "" {
			continue
		}
		kv := strings.SplitN(part, "=", 2)
		if len(kv) != 2 {
			parts = append(parts, "***")
			continue
		}
		v := kv[1]
		if len(v) <= 8 {
			v = strings.Repeat("*", len(v))
		} else {
			v = v[:3] + "******" + v[len(v)-3:]
		}
		parts = append(parts, kv[0]+"="+v)
	}
	return strings.Join(parts, "; ")
}
```

---

## `cli/internal/cli/skill.go`

```go
package cli

import (
	"bytes"
	"crypto/sha256"
	"encoding/json"
	"fmt"
	"io"
	"mime"
	"net/http"
	"net/url"
	"os"
	"path/filepath"
	"strings"
)

func runSkill(rt *Runtime, args []string) error {
	if len(args) == 0 || args[0] == "--help" || args[0] == "-h" || hasHelp(args[1:]) {
		skillHelp()
		return nil
	}
	switch args[0] {
	case "scenes":
		return runSkillScenes(rt, args[1:])
	case "offering":
		return runSkillOffering(rt, args[1:])
	case "product-scenes":
		return runSkillProductScenes(rt, args[1:])
	case "scene-skills":
		return runSkillSceneSkills(rt, args[1:])
	case "search":
		return runSkillSmart(rt, args[1:])
	case "download":
		return runSkillDownload(rt, args[1:])
	case "upload":
		return runSkillUpload(rt, args[1:], false)
	case "verify":
		return runSkillUpload(rt, args[1:], true)
	default:
		return fmt.Errorf("未知 skill 子命令: %s", args[0])
	}
}

func runSkillScenes(rt *Runtime, args []string) error {
	fs := newFS("skill scenes")
	var repo string
	fs.StringVar(&repo, "repo", "", "代码仓目录")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("repo", repo); err != nil {
		return err
	}
	gitURL, err := repoHTTPURL(repo)
	if err != nil {
		return err
	}

	offerings := []map[string]interface{}{}
	for page := 1; ; page++ {
		body := map[string]interface{}{"page": page, "pageSize": 20, "http_url": gitURL}
		resp, payload, err := rt.doJSON("POST", rt.CoreHarnessServer+"/core-harness/api/v1/offering/list", body, false)
		if err != nil {
			return emitReqErr(err)
		}
		if err := backendOK(resp, payload); err != nil {
			return emitBackendErr(err, payload)
		}
		raw, ok := dataField(payload).([]interface{})
		if !ok {
			return fmt.Errorf("产品接口 data 不是数组")
		}
		for _, item := range raw {
			if m, ok := item.(map[string]interface{}); ok {
				offerings = append(offerings, m)
			}
		}
		if len(raw) < 20 {
			break
		}
	}

	result := make([]map[string]interface{}, 0, len(offerings))
	for _, offering := range offerings {
		code := scalarString(offering["offering_id"])
		name, _ := offering["offering_cn_name"].(string)
		resp, payload, err := rt.doJSON("POST", rt.ChatServer+"/experience/harness/scenes", map[string]interface{}{"dimCode": code}, true)
		if err != nil {
			return emitReqErr(err)
		}
		if err := backendOK(resp, payload); err != nil {
			return emitBackendErr(err, payload)
		}
		result = append(result, map[string]interface{}{
			"offering_id": code, "product": name, "scenes": dataField(payload),
		})
	}
	success(requestID(), map[string]interface{}{"repo": repo, "http_url": gitURL, "products": result})
	return nil
}

// runSkillOffering 查询代码仓归属的产品列表。
// 调用 Core Harness POST /core-harness/api/v1/offering/list，
// body: {page, pageSize=20, http_url}；不携带会话 Cookie。
// 仓库 URL 可由 --repo 解析 origin，或由 --http_url 直接指定。
func runSkillOffering(rt *Runtime, args []string) error {
	fs := newFS("skill offering")
	var repo, httpURL string
	fs.StringVar(&repo, "repo", "", "代码仓目录，用于解析 origin HTTP URL")
	fs.StringVar(&httpURL, "http_url", "", "代码仓 HTTP URL，优先于 --repo")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if strings.TrimSpace(httpURL) == "" {
		if err := required("repo", repo); err != nil {
			return err
		}
		u, err := repoHTTPURL(repo)
		if err != nil {
			return err
		}
		httpURL = u
	} else {
		u, err := normalizeGitURL(httpURL)
		if err != nil {
			return err
		}
		httpURL = u
	}

	var offerings []map[string]interface{}
	for page := 1; ; page++ {
		body := map[string]interface{}{"page": page, "pageSize": 20, "http_url": httpURL}
		resp, payload, err := rt.doJSON("POST", rt.CoreHarnessServer+"/core-harness/api/v1/offering/list", body, false)
		if err != nil {
			return emitReqErr(err)
		}
		if err := backendOK(resp, payload); err != nil {
			return emitBackendErr(err, payload)
		}
		raw, ok := dataField(payload).([]interface{})
		if !ok {
			return fmt.Errorf("产品接口 data 不是数组")
		}
		for _, item := range raw {
			if m, ok := item.(map[string]interface{}); ok {
				offerings = append(offerings, m)
			}
		}
		if len(raw) < 20 {
			break
		}
	}
	success(requestID(), map[string]interface{}{"http_url": httpURL, "products": offerings})
	return nil
}

// runSkillProductScenes 按 dimCode 查询产品的场景列表。
// 调用 Chat POST /experience/harness/scenes，body: {dimCode}；携带会话 Cookie。
func runSkillProductScenes(rt *Runtime, args []string) error {
	fs := newFS("skill product-scenes")
	var dimCode string
	fs.StringVar(&dimCode, "dim_code", "", "维度编码（产品 offering_id）")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("dim_code", dimCode); err != nil {
		return err
	}
	resp, payload, err := rt.doJSON("POST", rt.ChatServer+"/experience/harness/scenes", map[string]interface{}{"dimCode": dimCode}, true)
	if err != nil {
		return emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return emitBackendErr(err, payload)
	}
	success(requestID(), map[string]interface{}{"dim_code": dimCode, "scenes": dataField(payload)})
	return nil
}

// runSkillSceneSkills 查询某场景下的 skill 列表。
// 调用 Chat POST /experience/harness/scene/skills，
// body: {firstScene, secondScene, dimType, dimName}；携带会话 Cookie。
func runSkillSceneSkills(rt *Runtime, args []string) error {
	fs := newFS("skill scene-skills")
	var firstScene, secondScene, dimType, dimName string
	fs.StringVar(&firstScene, "first_scene", "", "一级场景")
	fs.StringVar(&secondScene, "second_scene", "", "二级场景")
	fs.StringVar(&dimType, "dim_type", "", "维度类型")
	fs.StringVar(&dimName, "dim_name", "", "维度名称")
	if err := fs.Parse(args); err != nil {
		return err
	}
	for _, p := range []struct{ name, val string }{
		{"first_scene", firstScene},
		{"second_scene", secondScene},
		{"dim_type", dimType},
		{"dim_name", dimName},
	} {
		if err := required(p.name, p.val); err != nil {
			return err
		}
	}
	body := map[string]interface{}{
		"firstScene":  firstScene,
		"secondScene": secondScene,
		"dimType":     dimType,
		"dimName":     dimName,
	}
	resp, payload, err := rt.doJSON("POST", rt.ChatServer+"/experience/harness/scene/skills", body, true)
	if err != nil {
		return emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return emitBackendErr(err, payload)
	}
	success(requestID(), map[string]interface{}{
		"first_scene":  firstScene,
		"second_scene": secondScene,
		"dim_type":     dimType,
		"dim_name":     dimName,
		"skills":       latestSceneSkillVersions(dataField(payload)),
	})
	return nil
}

func runSkillSmart(rt *Runtime, args []string) error {
	fs := newFS("skill search")
	var query, sortBy, sortOrder string
	var page, pageSize int
	fs.StringVar(&query, "query", "", "检索关键字")
	fs.IntVar(&page, "page", 1, "页码")
	fs.IntVar(&pageSize, "page_size", 6, "每页数量")
	fs.StringVar(&sortBy, "sort_by", "downloads", "排序字段")
	fs.StringVar(&sortOrder, "sort_order", "desc", "排序方向")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("query", query); err != nil {
		return err
	}
	if page <= 0 || pageSize <= 0 {
		return fmt.Errorf("--page / --page_size 必须为正整数")
	}
	q := url.Values{}
	q.Set("pageNum", fmt.Sprint(page))
	q.Set("pageSize", fmt.Sprint(pageSize))
	q.Set("sortBy", sortBy)
	q.Set("sortOrder", sortOrder)
	q.Set("keyword", query)
	q.Set("searchMode", "smart")
	resp, payload, err := rt.doJSON("GET", rt.AICommunityServer+"/aiapp-v2/api/skills?"+q.Encode(), nil, false)
	if err != nil {
		return emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return emitBackendErr(err, payload)
	}
	success(requestID(), payload)
	return nil
}

func runSkillDownload(rt *Runtime, args []string) error {
	fs := newFS("skill download")
	var skillID, version, output, caller, downloadURL string
	fs.StringVar(&skillID, "skill_id", "", "Skill ID")
	fs.StringVar(&downloadURL, "url", "", "scene-skills 返回的 HTTPS 下载链接")
	fs.StringVar(&version, "version", "", "Skill 版本")
	fs.StringVar(&output, "output", "./skills", "下载目录")
	fs.StringVar(&caller, "caller_id", "", "可选：校验登录调用者工号，不能覆盖会话身份")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if flagWasSet(fs, "url") {
		if flagWasSet(fs, "skill_id") || flagWasSet(fs, "version") || flagWasSet(fs, "caller_id") {
			return fmt.Errorf("--url 不能与 --skill_id、--version 或 --caller_id 同时使用")
		}
		return downloadSkillByURL(rt, downloadURL, output)
	}
	if err := required("skill_id", skillID); err != nil {
		return err
	}
	uid, err := rt.callerID(caller)
	if err != nil {
		return err
	}
	q := url.Values{}
	q.Set("userId", uid)
	if version != "" {
		q.Set("version", version)
	}
	// 下载接口需要内部 token，由 DeepWiki 转发、在服务端解密并代理资源文件，
	// CLI 不接触明文 token。
	endpoint := rt.ChatServer + "/app/cli/skill/" + url.PathEscape(skillID) + "/download?" + q.Encode()
	req, err := http.NewRequest(http.MethodPost, endpoint, nil)
	if err != nil {
		return err
	}
	req.Header.Set("Accept", "application/octet-stream")
	if rt.Debug {
		fmt.Fprintf(os.Stderr, "[debug] POST %s\n", endpoint)
	}
	client := rt.httpClient()
	// 与 doJSON 保持一致：301/302/303 不能把 POST 静默降级为 GET。
	client.CheckRedirect = apiRedirectPolicy
	r, err := client.Do(req)
	if err != nil {
		return emitReqErr(err)
	}
	defer r.Body.Close()
	if r.StatusCode < 200 || r.StatusCode >= 300 {
		raw, _ := io.ReadAll(io.LimitReader(r.Body, 64*1024))
		return emitBackendErr(httpStatusError(r), strings.TrimSpace(string(raw)))
	}

	dir, err := resolveOutputDir(output)
	if err != nil {
		return err
	}
	name := downloadFileName(r, skillID, version)
	if !strings.EqualFold(filepath.Ext(name), ".zip") {
		name += ".zip"
	}
	fallback := strings.TrimSuffix(name, filepath.Ext(name))
	temp, err := os.CreateTemp(dir, ".skill-*.part")
	if err != nil {
		return err
	}
	defer os.Remove(temp.Name())
	n, copyErr := io.Copy(temp, r.Body)
	closeErr := temp.Close()
	if copyErr != nil {
		return copyErr
	}
	if closeErr != nil {
		return closeErr
	}
	folder, err := extractZipArchive(temp.Name(), dir, fallback)
	if err != nil {
		return emitBackendErr(fmt.Errorf("Skill 下载响应不是有效的 ZIP 文件，请重试"), nil)
	}
	success(requestID(), map[string]interface{}{"skill_id": skillID, "version": nullable(version), "path": folder, "bytes": n})
	return nil
}

func downloadSkillByURL(rt *Runtime, downloadURL, output string) error {
	downloadURL = strings.TrimSpace(downloadURL)
	parsed, err := url.Parse(downloadURL)
	if err != nil || !validSkillDownloadURL(parsed) {
		return fmt.Errorf("--url 必须是有效的 HTTPS 下载链接，且不能含内嵌账号信息或片段")
	}
	// 资源服务要求内部 token，由 DeepWiki 服务端解密注入并代理拉取，CLI 不接触 token。
	payload, err := json.Marshal(map[string]string{"url": downloadURL})
	if err != nil {
		return err
	}
	endpoint := rt.ChatServer + "/app/cli/skill/download-url"
	req, err := http.NewRequest(http.MethodPost, endpoint, bytes.NewReader(payload))
	if err != nil {
		return err
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Accept", "application/zip, application/octet-stream")
	if rt.Debug {
		fmt.Fprintf(os.Stderr, "[debug] POST %s\n", endpoint)
	}
	client := rt.httpClient()
	// 与 doJSON 保持一致：301/302/303 不能把 POST 静默降级为 GET。
	client.CheckRedirect = apiRedirectPolicy
	resp, err := client.Do(req)
	if err != nil {
		return emitReqErr(fmt.Errorf("Skill ZIP 下载请求失败，请检查链接、网络、证书和超时设置"))
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return emitBackendErr(fmt.Errorf("Skill ZIP 下载失败（HTTP %d），请用 scene-skills 重新获取下载链接", resp.StatusCode), nil)
	}

	dir, err := resolveOutputDir(output)
	if err != nil {
		return err
	}
	urlHash := sha256.Sum256([]byte(parsed.String()))
	fallback := fmt.Sprintf("skill-%x", urlHash[:8])
	name := downloadFileName(resp, fallback, "")
	if !filepath.IsLocal(name) || !strings.EqualFold(filepath.Ext(name), ".zip") {
		name = fallback + ".zip"
	}
	temp, err := os.CreateTemp(dir, ".skill-*.part")
	if err != nil {
		return err
	}
	defer os.Remove(temp.Name())
	n, copyErr := io.Copy(temp, resp.Body)
	closeErr := temp.Close()
	if copyErr != nil {
		return copyErr
	}
	if closeErr != nil {
		return closeErr
	}
	// 目标目录只保留解压后的文件夹，ZIP 临时文件用完即删。
	folder, err := extractZipArchive(temp.Name(), dir, strings.TrimSuffix(name, ".zip"))
	if err != nil {
		return emitBackendErr(fmt.Errorf("下载链接未返回有效的 ZIP 文件，请用 scene-skills 重新获取下载链接"), nil)
	}
	success(requestID(), map[string]interface{}{"skill_id": nil, "version": nil, "path": folder, "bytes": n})
	return nil
}

func validSkillDownloadURL(u *url.URL) bool {
	return u.Scheme == "https" && u.Hostname() != "" && u.User == nil && u.Fragment == ""
}

func downloadFileName(resp *http.Response, skillID, version string) string {
	if disposition := resp.Header.Get("Content-Disposition"); disposition != "" {
		if _, params, err := mime.ParseMediaType(disposition); err == nil {
			if v := filepath.Base(strings.TrimSpace(params["filename"])); v != "." && v != "" {
				return v
			}
		}
	}
	base := skillID
	if version != "" {
		base += "-" + version
	}
	return base + ".zip"
}

func runSkillUpload(rt *Runtime, args []string, parse bool) error {
	fs := newFS("skill upload")
	var file, business, caller string
	fs.StringVar(&file, "file", "", "Skill ZIP")
	fs.StringVar(&business, "business_dimension", "", "业务维度")
	fs.StringVar(&caller, "caller_id", "", "可选：校验登录调用者工号，不能覆盖会话身份")
	if err := fs.Parse(args); err != nil {
		return err
	}
	if err := required("file", file); err != nil {
		return err
	}
	uid, err := rt.callerID(caller)
	if err != nil {
		return err
	}
	q := url.Values{}
	q.Set("userId", uid)
	if business != "" {
		q.Set("businessDimension", business)
	}
	path := "/aiapp-v2/api/skills/upload"
	if parse {
		path += "/parse"
	}
	resp, payload, err := rt.doMultipart(rt.AICommunityServer+path, q, "file", file, false)
	if err != nil {
		return emitReqErr(err)
	}
	if err := backendOK(resp, payload); err != nil {
		return emitBackendErr(err, payload)
	}
	success(requestID(), payload)
	return nil
}

func skillHelp() {
	plainHelp(`用法:
  coreinsight-cli skill scenes --repo .
  coreinsight-cli skill offering --repo .
  coreinsight-cli skill offering --http_url <代码仓 HTTP URL>
  coreinsight-cli skill product-scenes --dim_code <产品 offering_id>
  coreinsight-cli skill scene-skills --first_scene <一级场景> --second_scene <二级场景> --dim_type <维度类型> --dim_name <维度名称>
  coreinsight-cli skill search --query <关键字> [--page 1] [--page_size 6] [--sort_by downloads] [--sort_order desc]
  coreinsight-cli skill download --skill_id <id> [--version <version>] [--output ./skills]
  coreinsight-cli skill download --url <scene-skills 返回的 HTTPS 链接> [--output ./skills]
  coreinsight-cli skill upload --file <skill.zip> [--business_dimension <维度>]
  coreinsight-cli skill verify --file <skill.zip> [--business_dimension <维度>]

场景 Skill 查询使用 scene-skills，四个参数分别作为结构化字段发送到
    POST /experience/harness/scene/skills；产品级场景使用 --dim_type "产品级"。
每个场景 Skill 的 versions 仅保留最新一条：优先按 uploadDate，时间相同或均无有效时间时比较数字版本号。
按市场 ID 下载、上传和校验自动从登录会话读取 caller_id，映射为市场接口既有 userId；不接受 --user_id。
可选 --caller_id 仅校验与会话一致，不能覆盖身份。
--version 可选；不传时由服务端选择版本，CLI 不硬编码版本或擅自补 latest。
按链接下载使用所选 Skill 的 versions[0].downloadUrl：链接以 POST body 发送到
    Chat 服务的 /app/cli/skill/download-url，由服务端注入内部 token 代理拉取 ZIP
    并回传；请求不携带 CLI 登录凭证，CLI 不接触内部 token。
--url 与 --skill_id、--version、--caller_id 不能混用。
两条下载通道均先校验 ZIP 再自动解压并删除 ZIP：--output 目录只保留解压后的
    Skill 文件夹（共享同一顶层目录时目录名即该顶层目录，否则用下载文件名）。

注: skill offering 的产品列表请求不携带会话 Cookie，但仍需先执行
    coreinsight-cli auth login --caller_id <工号> 通过本地登录校验（与 skill scenes 一致）。
`)
}
```

---

## `cli/internal/cli/skill_versions.go`

```go
package cli

import (
	"strconv"
	"strings"
	"time"
)

// latestSceneSkillVersions keeps the response shape and all metadata, reducing
// only each skill's versions array. The backend's ordering is not assumed.
func latestSceneSkillVersions(data interface{}) interface{} {
	skills, ok := data.([]interface{})
	if !ok {
		return data
	}
	for _, item := range skills {
		skill, ok := item.(map[string]interface{})
		if !ok {
			continue
		}
		versions, ok := skill["versions"].([]interface{})
		if !ok || len(versions) <= 1 {
			continue
		}
		var latest map[string]interface{}
		for _, item := range versions {
			version, ok := item.(map[string]interface{})
			if ok && (latest == nil || sceneSkillVersionNewer(version, latest)) {
				latest = version
			}
		}
		if latest != nil {
			skill["versions"] = []interface{}{latest}
		}
	}
	return data
}

func sceneSkillVersionNewer(candidate, current map[string]interface{}) bool {
	candidateDate := sceneSkillUploadDate(candidate["uploadDate"])
	currentDate := sceneSkillUploadDate(current["uploadDate"])
	if !candidateDate.Equal(currentDate) {
		return candidateDate.After(currentDate)
	}

	// For equal/missing timestamps, compare dotted numeric versions numerically
	// (0.2.10 > 0.2.9). Keep backend order for ties or unrecognized version labels.
	candidateVersion, candidateOK := sceneSkillVersionParts(candidate["version"])
	currentVersion, currentOK := sceneSkillVersionParts(current["version"])
	if !candidateOK || !currentOK {
		return false
	}
	for i := 0; i < len(candidateVersion) || i < len(currentVersion); i++ {
		var a, b uint64
		if i < len(candidateVersion) {
			a = candidateVersion[i]
		}
		if i < len(currentVersion) {
			b = currentVersion[i]
		}
		if a != b {
			return a > b
		}
	}
	return false
}

func sceneSkillUploadDate(value interface{}) time.Time {
	raw, _ := value.(string)
	// The service's unzoned uploadDate is a China Standard Time wall clock.
	for _, layout := range []string{time.RFC3339Nano, "2006-01-02 15:04:05"} {
		if parsed, err := time.ParseInLocation(layout, strings.TrimSpace(raw), time.FixedZone("CST", 8*60*60)); err == nil {
			return parsed
		}
	}
	return time.Time{}
}

func sceneSkillVersionParts(value interface{}) ([]uint64, bool) {
	raw, _ := value.(string)
	raw = strings.TrimPrefix(strings.TrimSpace(raw), "v")
	parts := strings.Split(raw, ".")
	numbers := make([]uint64, len(parts))
	for i, part := range parts {
		number, err := strconv.ParseUint(part, 10, 64)
		if err != nil {
			return nil, false
		}
		numbers[i] = number
	}
	return numbers, true
}
```

---

## `cli/internal/cli/usage_report.go`

```go
package cli

import (
	"bytes"
	"encoding/json"
	"net/http"
	"os"
	"strconv"
	"strings"
	"time"
)

const (
	defaultUsageReportTimeout = 2 * time.Second
	usageReportPath           = "/app/cli/usage/report"
	usageArgsMaxLen           = 1024
	usageArgsMask             = "***"
)

// usageSensitiveFlags 的值需要在统计上报中脱敏，避免凭证落库。
var usageSensitiveFlags = map[string]bool{
	"--password":  true,
	"-password":   true,
	"-p":          true,
	"--token":     true,
	"--cookie":    true,
	"--body":      true,
	"-body":       true,
	"--body-file": true,
	"-body-file":  true,
}

func isSensitiveUsageFlag(name string) bool {
	if usageSensitiveFlags[name] {
		return true
	}
	return strings.HasPrefix(name, "--auth-") || strings.HasPrefix(name, "-auth-")
}

func usageReportTimeout() time.Duration {
	v := strings.TrimSpace(os.Getenv("COREINSIGHT_USAGE_REPORT_TIMEOUT"))
	if v == "" {
		return defaultUsageReportTimeout
	}
	n, err := strconv.Atoi(v)
	if err != nil || n <= 0 {
		return defaultUsageReportTimeout
	}
	return time.Duration(n) * time.Second
}

// usageCommandName 取命令名与一级子命令，例如 "skill search"、"rag"。
// 帮助请求和空命令不上报。
func usageCommandName(args []string) string {
	if len(args) == 0 {
		return ""
	}
	name := args[0]
	if name == "help" || strings.HasPrefix(name, "-") {
		return ""
	}
	if len(args) > 1 && args[1] != "" && !strings.HasPrefix(args[1], "-") {
		name += " " + args[1]
	}
	return name
}

// usageArgsForCommand 返回要上报的参数。登录命令可能携带明文凭据
// （如 -password、--body 中的 password 字段），一律不记录参数。
func usageArgsForCommand(command string, args []string) string {
	if command == "auth login" {
		return ""
	}
	return usageArgs(args)
}

// usageArgs 返回脱敏并截断后的命令参数，格式为空格拼接的字符串。
// 通用敏感参数及 skill download 的签名 URL 值替换为 ***。
func usageArgs(args []string) string {
	skillDownload := len(args) >= 2 && args[0] == "skill" && args[1] == "download"
	isSensitive := func(name string) bool {
		return isSensitiveUsageFlag(name) || (skillDownload && (name == "--url" || name == "-url"))
	}
	sanitized := make([]string, 0, len(args))
	for i := 0; i < len(args); i++ {
		arg := args[i]
		if key, _, ok := strings.Cut(arg, "="); ok && isSensitive(key) {
			sanitized = append(sanitized, key+"="+usageArgsMask)
			continue
		}
		if isSensitive(arg) {
			sanitized = append(sanitized, arg)
			if i+1 < len(args) {
				sanitized = append(sanitized, usageArgsMask)
				i++
			}
			continue
		}
		sanitized = append(sanitized, arg)
	}
	return truncateUsageArgs(strings.Join(sanitized, " "))
}

func truncateUsageArgs(s string) string {
	runes := []rune(s)
	if len(runes) <= usageArgsMaxLen {
		return s
	}
	return string(runes[:usageArgsMaxLen])
}

type usageReportPayload struct {
	Command   string `json:"command"`
	UserID    string `json:"user_id,omitempty"`
	EventTime string `json:"event_time"`
	Args      string `json:"args,omitempty"`
}

// usageReportURL 使用 Chat 服务基址拼接上报路径。CLI 全部业务接口都挂在
// <ChatServer>/... 下，上报必须同样带 /chat 前缀，否则生产网关会返回 405。
func (rt *Runtime) usageReportURL() string {
	chat := strings.TrimRight(strings.TrimSpace(rt.ChatServer), "/")
	if chat == "" {
		chat = strings.TrimRight(rt.CoreInsightServer, "/") + "/chat"
	}
	return chat + usageReportPath
}

// startUsageReport 在后台异步上报一次命令调用，返回完成信号。
// 调用方必须在进程退出前用 waitUsageReport 等待，避免命令执行过快时
// 上报 goroutine 被进程退出直接丢弃。
func (rt *Runtime) startUsageReport(command string, args []string) <-chan struct{} {
	done := make(chan struct{})
	if command == "" {
		close(done)
		return done
	}
	payload := usageReportPayload{
		Command:   command,
		EventTime: time.Now().Format(time.RFC3339),
		Args:      usageArgsForCommand(command, args),
	}
	if rt.Session != nil {
		payload.UserID = rt.Session.callerID()
	}
	raw, err := json.Marshal(payload)
	if err != nil {
		close(done)
		return done
	}
	url := rt.usageReportURL()
	go func() {
		defer close(done)
		client := rt.httpClient()
		client.Timeout = rt.UsageReportTimeout
		req, err := http.NewRequest(http.MethodPost, url, bytes.NewReader(raw))
		if err != nil {
			return
		}
		req.Header.Set("Content-Type", "application/json")
		req.Header.Set("Accept", "application/json")
		resp, err := client.Do(req)
		if err != nil {
			return
		}
		_ = resp.Body.Close()
	}()
	return done
}

// waitUsageReport 最多等待上报完成 timeout，超时后直接返回，保证上报
// 失败或网络不可达不影响命令本身的退出码和输出。
func (rt *Runtime) waitUsageReport(done <-chan struct{}) {
	if done == nil {
		return
	}
	timeout := rt.UsageReportTimeout
	if timeout <= 0 {
		timeout = defaultUsageReportTimeout
	}
	timer := time.NewTimer(timeout)
	defer timer.Stop()
	select {
	case <-done:
	case <-timer.C:
	}
}
```

---

## `cli/internal/cli/util.go`

```go
package cli

import (
	"encoding/json"
	"fmt"
	"net/url"
	"os/exec"
	"path/filepath"
	"regexp"
	"strconv"
	"strings"
)

func csvList(s string) []string {
	if strings.TrimSpace(s) == "" {
		return nil
	}
	parts := strings.Split(s, ",")
	out := make([]string, 0, len(parts))
	for _, p := range parts {
		if v := strings.TrimSpace(p); v != "" {
			out = append(out, v)
		}
	}
	return out
}

func routePayload(kb, products, departments, scenes string) (string, []string, error) {
	choices := []struct {
		key string
		raw string
	}{{"kb_sns", kb}, {"products", products}, {"departments", departments}, {"scenes", scenes}}
	selected := ""
	var values []string
	count := 0
	for _, c := range choices {
		if v := csvList(c.raw); len(v) > 0 {
			selected, values = c.key, v
			count++
		}
	}
	if count != 1 {
		return "", nil, fmt.Errorf("--kb_sns / --products / --departments / --scenes 必须且只能选择一个")
	}
	return selected, values, nil
}

var scpGitRe = regexp.MustCompile(`^([^@]+@)?([^:]+):(.+)$`)

func normalizeGitURL(raw string) (string, error) {
	raw = strings.TrimSpace(raw)
	if raw == "" {
		return "", fmt.Errorf("Git remote URL 为空")
	}
	if m := scpGitRe.FindStringSubmatch(raw); m != nil && !strings.Contains(raw, "://") {
		raw = "https://" + m[2] + "/" + m[3]
	}
	u, err := url.Parse(raw)
	if err != nil {
		return "", err
	}
	switch strings.ToLower(u.Scheme) {
	case "ssh", "git":
		u.Scheme = "https"
	case "http", "https":
	default:
		return "", fmt.Errorf("不支持的 Git remote scheme: %s", u.Scheme)
	}
	u.User = nil
	u.RawQuery = ""
	u.Fragment = ""
	if u.Scheme == "https" && (u.Port() == "22" || u.Port() == "29418") {
		u.Host = u.Hostname()
	}
	u.Path = strings.TrimSuffix(u.Path, ".git")
	u.Path = strings.TrimRight(u.Path, "/")
	return u.String(), nil
}

func repoHTTPURL(repo string) (string, error) {
	abs, err := filepath.Abs(repo)
	if err != nil {
		return "", err
	}
	out, err := exec.Command("git", "-C", abs, "remote", "get-url", "origin").CombinedOutput()
	if err != nil {
		return "", fmt.Errorf("读取 git origin 失败: %v: %s", err, strings.TrimSpace(string(out)))
	}
	return normalizeGitURL(strings.TrimSpace(string(out)))
}

func required(name, v string) error {
	if strings.TrimSpace(v) == "" {
		return fmt.Errorf("缺少必填参数 --%s", name)
	}
	return nil
}

func scalarString(v interface{}) string {
	switch x := v.(type) {
	case string:
		return x
	case float64:
		return strconv.FormatFloat(x, 'f', -1, 64)
	case float32:
		return strconv.FormatFloat(float64(x), 'f', -1, 32)
	case int:
		return strconv.Itoa(x)
	case int64:
		return strconv.FormatInt(x, 10)
	case json.Number:
		return x.String()
	case nil:
		return ""
	default:
		return fmt.Sprint(v)
	}
}
```

---

## `cli/internal/cli/version.go`

```go
package cli

import (
	"runtime/debug"
	"strings"
)

// Release builds may populate these using -ldflags -X. Source builds use Go's
// module/VCS metadata instead of reporting an unrelated fixed release number.
var Version, Commit, BuildTime string

type buildVersion struct {
	Name       string `json:"name"`
	Version    string `json:"version"`
	Commit     string `json:"commit,omitempty"`
	CommitTime string `json:"commit_time,omitempty"`
	BuildTime  string `json:"build_time,omitempty"`
	Modified   bool   `json:"modified"`
	GoVersion  string `json:"go_version,omitempty"`
}

func currentBuildVersion() buildVersion {
	info, _ := debug.ReadBuildInfo()
	return resolveBuildVersion(info, Version, Commit, BuildTime)
}

func resolveBuildVersion(info *debug.BuildInfo, release, commit, buildTime string) buildVersion {
	result := buildVersion{Name: "coreinsight-cli", Version: strings.TrimSpace(release), Commit: strings.TrimSpace(commit), BuildTime: strings.TrimSpace(buildTime)}
	if info != nil {
		result.GoVersion = info.GoVersion
		if result.Version == "" && info.Main.Version != "(devel)" {
			result.Version = info.Main.Version
		}
		for _, setting := range info.Settings {
			switch setting.Key {
			case "vcs.revision":
				if result.Commit == "" {
					result.Commit = setting.Value
				}
			case "vcs.time":
				result.CommitTime = setting.Value
			case "vcs.modified":
				result.Modified = setting.Value == "true"
			}
		}
	}
	if result.Version == "" {
		result.Version = "dev"
		if result.Commit != "" {
			short := result.Commit
			if len(short) > 12 {
				short = short[:12]
			}
			result.Version += "+" + short
		}
		if result.Modified {
			result.Version += ".dirty"
		}
	}
	return result
}
```
