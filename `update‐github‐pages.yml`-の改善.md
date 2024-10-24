# 経緯
## [Issue](https://github.com/opensourcecobol/opensourcecobol4j/issues/522) より
forkされたブランチに、fork元の変更を同期すると、CIが失敗した。
このCIはGitHubページをリリースする機能を含んだワークフローで、forkしたブランチには不要なものなので、そこでは実行しないようにする。

# 対応の概略
リポジトリを指定してワークフローのジョブを制御する方法が公式のドキュメントに書いていたので、これを試してみる。

https://docs.github.com/ja/actions/writing-workflows/choosing-when-your-workflow-runs/using-conditions-to-control-job-execution

# 実際の対応

# 結果