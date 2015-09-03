Welcome to the task-board wiki!

# Table of Contents

* [[デモ環境へのデプロイ手順]]

* request-specのautodocが更新されない件

  `AUTODOC=1 rspec` だと更新／作成されなかった。 `AUTODOC=1 bundle exec rspec` だとOK。何か設定が足りていない？

  APIドキュメントの並び順(specの実行順序)をランダムにしたくないなら `AUTODOC=1 bundle exec rspec --order default` てな具合