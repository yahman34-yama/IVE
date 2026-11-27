# IVE
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IVE Pinterest Random</title>
  <script>
    const queries = [
      "IVE Gaeul",
      "IVE Yujin",
      "IVE Rei",
      "IVE Wonyoung",
      "IVE Liz",
      "IVE Leeseo",
      "IVE"
    ];

    const picked = queries[Math.floor(Math.random() * queries.length)];
    const url = "https://www.pinterest.com/search/pins/?q=" + encodeURIComponent(picked);
    window.location.replace(url);
  </script>
</head>
<body>
  <p>IVEのPinterest検索画面に移動中...</p>
</body>
</html>
