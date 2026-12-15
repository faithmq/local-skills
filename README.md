# local-skills（无公开上游的本机 skill 镜像）

这些 skill 原本只存在于某台机器的 `~/.agents/skills/`（gbrain / cc-switch / 公司内部 等安装器放入），magpie WebDAV 同步不了文件夹，故整理为 git 源，供两台机器以 GitHub 源安装、各自拉取。
- hyperframes-core/animation/audio/creative/keyframes、general-video：来自 hyperframes 套件的拆分版（上游 heygen-com/hyperframes 只提供合并版）
- design-*、brandkit、image*、stitch-design-taste：gbrain 市场的设计类 skill
- pentest-*、ethical-hacking-*、shodan-*：安全类（作者 zebbern）
- orchestration、skill-creator、frontend-design、web-article-extractor、wbp-*：其他
更新：改文件后 commit + push，然后 `magpie library skill update <name>`。
