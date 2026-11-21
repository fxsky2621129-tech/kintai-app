燃料管理 v1.1.1（オドメーター版）
GitHub Pages URL: https://fxsky2621129-tech.github.io/kintai-app/fuel-odometer/
旧URLで前バージョンが表示される問題に備え、以前のfuel-manager/とは異なるService Workerスコープで提供。
同じGitHub Pagesのoriginを使用し、localStorageキー fuel-manager-v1 を引き継ぎます（ブラウザプロファイルが同じ場合）。
オドメーター（積算距離）入力から前回値との差で走行距離を計算。初回値は基準値として扱う。
A4印刷、月間集計、給油店別集計、CSV、JSONバックアップ対応。
