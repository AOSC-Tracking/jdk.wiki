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
- 检查上一版本的patch来源并重新apply上游更新，检查是否仍需要，对于 `FROM AOSC` 的 patch，手动进行 cherry-pick
- 检查 Debian 中是否有需要的patch（`https://salsa.debian.org/openjdk-team/openjdk/tree/openjdk-XX`）
- 对于LTS版本，可查看 Alpine 的 patches （`https://git.alpinelinux.org/aports/tree/community/openjdkXX`）
- 记得更新 default branch
