### linux便利コマンド

**まとめてファイル検索**

```find ./ -name '*2023-05*' -type f -print | xargs grep 'ERROR'```