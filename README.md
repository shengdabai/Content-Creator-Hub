# Content Creator Hub

[English](#english) · [简体中文](#简体中文)

## English

Three separate Python tools for drafting X posts and making YouTube videos. To try drafting without a model account or social login, start with the local X Content MVP and submit sample text. It generates and scores drafts without publishing them.

| Tool | Entry point | What it does |
| --- | --- | --- |
| X Content MVP | [Web app guide](x-content-mvp/README.md) | Extracts ideas, builds a style profile, generates and scores drafts, and keeps them in local SQLite. |
| X Poster | [x-poster.py](x-poster/x-poster.py) | Uses Anthropic to help draft posts and threads. Publishing via X API v2 requires X credentials and interactive confirmation. |
| YouTube Creator | [youtube-creator.py](youtube-creator/youtube-creator.py) | Uses Anthropic for scripts, `edge-tts` for speech, and FFmpeg for video. Upload requires separate YouTube OAuth and interactive confirmation. |

### Try local drafting

Use Python 3.11 or later for the web app (verified with Python 3.13). After cloning, run these commands from the repository root in a fresh checkout without a local `.env` in `x-content-mvp/`:

```bash
cd x-content-mvp
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
OPENAI_API_KEY='' python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Dependency installation may need internet access. Open <http://127.0.0.1:8000/>, paste sample text into the source text box, leave the URL and image blank, and click **Generate Drafts**. The app uses built-in rules to generate and score drafts, saves the results in `data/x_content_mvp.db`, and shows them on the source page. Press Ctrl+C to stop the server.

Keep this server on loopback. The app serves uploaded images locally and is not a hosted multi-user service. Providing a URL can make the server fetch it. Configuring a model key can send input, including uploaded images used for analysis, to your selected API. Neither is needed for the text-only trial.

### CLI boundaries

- To use X Poster, install `anthropic`, `python-dotenv`, and `tweepy` in a separate virtual environment, then run `python3 x-poster.py` from `x-poster/`. Model calls require Anthropic credentials. Posting needs additional X credentials. If you decline the publisher prompt, the CLI saves a local draft.
- To use YouTube Creator, install `anthropic`, `python-dotenv`, `edge-tts`, `google-auth-oauthlib`, and `google-api-python-client` in a separate environment and make FFmpeg and FFprobe available. Run `python3 youtube-creator.py` from `youtube-creator/`. Audio generation with `edge-tts` requires internet access. Upload can open a browser to authorize YouTube and defaults to private visibility unless changed.
- Check the final account, content, and YouTube visibility in the interactive terminal before typing `PUBLISH`. Starting either CLI and asking it to draft is not an offline test.

### Verify without external accounts

From the repository root, install the web app's test requirements in a virtual environment, then run:

```bash
python -m pip install -r x-content-mvp/requirements-dev.txt
python -m unittest discover -s tests -v
```

[Web tests](tests/test_web_security.py) use a temporary database and simulated network responses. [Video tests](tests/test_youtube_security.py) use test files and simulated subprocesses. These checks do not verify live model calls, X posting, speech/video rendering, or YouTube login and upload. The [Repository Hygiene workflow](.github/workflows/repository-hygiene.yml) checks repository files and does not run these product tests.

## 简体中文

三个独立的 Python 工具，用于起草 X 帖文和制作 YouTube 视频。第一次试用建议选 X 内容创作网页。只用示例文字就能生成和评分草稿，不用模型密钥、社交账号，也不会发布。

| 工具 | 入口 | 用途 |
| --- | --- | --- |
| X 内容创作网页 | [使用说明](x-content-mvp/README.md) | 提取要点、整理风格、生成和评分草稿，结果存在本机 SQLite。 |
| X 发布终端工具 | [x-poster.py](x-poster/x-poster.py) | 通过 Anthropic 模型辅助起草。单条或串帖需配置 X API v2 凭证并在终端确认发布。 |
| YouTube 制作终端工具 | [youtube-creator.py](youtube-creator/youtube-creator.py) | 通过 Anthropic 模型撰写脚本，用 `edge-tts` 配音、FFmpeg 合成。上传需要单独的 YouTube OAuth 授权和终端确认。 |

### 不用密钥试用

网页端需要 Python 3.11 或更新版本，已用 Python 3.13 验证。克隆后，从仓库根目录运行[本机启动命令](#try-local-drafting)。依赖安装可能需要联网。打开 <http://127.0.0.1:8000/>，在正文输入框粘贴一段不含个人信息的示例文字，留空网址和图片，然后点 **Generate Drafts**。页面会显示按内置规则生成的草稿和评分。数据写入 `x-content-mvp/data/x_content_mvp.db`。试完按 Ctrl+C 关闭服务。

服务仅供本机访问。上传的图片会保存在本机，并由应用提供预览。填写网址可能触发网页抓取。配置模型后，模型请求可能包含输入内容或用于分析的图片。这两种联网操作都不是试用的前提。

两套终端工具的依赖和外部服务见 [CLI 说明](#cli-boundaries)。确认发布或上传前，检查目标账号、内容和视频可见性。YouTube 上传默认是私密，实际可见性以终端确认时显示的值为准。

在仓库根目录按[验证命令](#verify-without-external-accounts)运行离线用例。测试使用临时数据或模拟响应，不代替真实模型、X 发布、音视频合成或 YouTube 上传的验收。

## References · 相关项目

Maintained by [Tony Sheng](https://github.com/shengdabai).

- [AI Video Workflow](https://github.com/shengdabai/ai-video-workflow)
- [AI Video Generator](https://github.com/shengdabai/ai-video-generator)
- [Small-yet-smart-programs](https://github.com/shengdabai/Small-yet-smart-programs)

Keep keys, private data, and account details out of Git and public issues. See [SECURITY.md](SECURITY.md) for private reporting.

请勿提交密钥、私人材料和账号信息。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。

## License · 许可证

[MIT](LICENSE) © Tony (Sheng)
