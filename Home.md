## 更新
### TL;DR
- `https://github.com/openjdk/jdk`
- `https://github.com/openjdk/jdkXXu`
- `https://github.com/loongson/jdk`
- `https://github.com/loongson/jdkXXu` (LTS Only)
- `https://salsa.debian.org/openjdk-team/openjdk/tree/openjdk-XX`
- `https://git.alpinelinux.org/aports/tree/community/openjdkXX` (LTS Only)
- `https://github.com/AOSC-Tracking/jdk/tree/aosc/XX/XXXX`
- update default branch
- <https://wiki.openjdk.org/display/JDKUpdates>

### Too Short; Don't Read
- 从上游拉取对应tag并创建对应分支`aosc/VER`
- 拉取 [loongson/jdk](https://github.com/loongson/jdk) `loongarch-port` 分支中，下一个版本的合并提交的第一父提交并squash合并
  对于非LTS版本：
  ```
  git fetch git@github.com:loongson/jdk.git loongarch-port # 拉取移植上游
  git merge-base FETCH_HEAD HEAD # 查找合并点
  git log FETCH_HEAD --merges | grep -C20 86f9b3f52a06 # 查找合并提交
  git merge 47b2742151965bfe073fba5fc22d2ae7a708a1dd --squash # 挤压合并
  # 检查后提交，消息为 "FROM LOONGSON: loongarch port"，请保留自动生成的 squash merge 消息
  ```
  对于LTS版本，直接在loongson对应的LTS仓库中寻找合并提交并挤压合并。
- 检查上一版本的patch来源并重新apply上游更新，检查是否仍需要。
  对于 `FROM AOSC` 的 patch，请手动判断是否需要并进行 cherry-pick
- 检查 Debian 中是否有需要的patch（`https://salsa.debian.org/openjdk-team/openjdk/tree/openjdk-XX`）
  请在patch前添加 `FROM DEBIAN: ` 前缀并在消息中使用 `Link: ` tag 标记来源。
- 对于LTS版本，可查看 Alpine 的 patches （`https://git.alpinelinux.org/aports/tree/community/openjdkXX`）
  请在patch前添加 `FROM ALPINE: ` 前缀并在消息中使用 `Link: ` tag 标记来源。
- 更新 default branch
