# teamboard-multicloud
TanStack Startで構築した、チーム用のファイル共有・掲示板アプリ。スレッド単位の権限管理に対応。アプリのコードと権限判定ロジックを共通化し、AWS（Lambda）とGCP（Cloud Run）へそれぞれ独立してデプロイ。認証・DB・ストレージはクラウドごとに分離。
