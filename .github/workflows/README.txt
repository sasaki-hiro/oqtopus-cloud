          docker pull pgsty/silo
          docker save -o minio.tar pgsty/silo

          docker pull mysql:8.0
          docker save -o db.tar mysql:8.0

          docker pull pgsty/mc
          docker save -o mc.tar pgsty/mc

これらは一度作成すれば再作成は原則不要。重要な更新がある場合対処する