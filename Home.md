<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>魔法貓甜點鋪 Magic Cat Dessert</title>
  <style>
    body {
      font-family: 'PingFang TC', 'Microsoft JhengHei', sans-serif;
      background: #faf4ed;
      padding: 20px;
      color: #4a3b32;
      margin: 0;
    }
    .container {
      max-width: 500px;
      margin: 0 auto;
      background: white;
      padding: 24px;
      border-radius: 20px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.06);
      border: 2px solid #f3e5d8;
    }
    .banner-box {
      width: 100%;
      border-radius: 12px;
      overflow: hidden;
      margin-bottom: 15px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.08);
      background: #fcecdb;
    }
    .banner-img {
      width: 100%;
      height: auto;
      display: block;
    }
    h1 {
      color: #5c3a21;
      font-size: 24px;
      text-align: center;
      margin-bottom: 4px;
      font-weight: bold;
    }
    .subtitle {
      text-align: center;
      font-size: 14px;
      color: #8c7362;
      margin-bottom: 15px;
    }
    .limit-badge {
      background: #fff1e6;
      color: #a84216;
      padding: 10px 14px;
      border-radius: 10px;
      text-align: center;
      font-size: 13px;
      font-weight: bold;
      margin-bottom: 20px;
      border: 1px solid #ffd8be;
      line-height: 1.6;
    }
    .section-title {
      font-size: 16px;
      font-weight: bold;
      margin: 18px 0 10px 0;
      color: #5c3a21;
      border-bottom: 2px dashed #e8d5c4;
      padding-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      background: #fdfaf7;
      padding: 10px 12px;
      border-radius: 10px;
    }
    .form-group {
      margin-bottom: 12px;
    }
    .form-group label {
      display: block;
      font-size: 13px;
      margin-bottom: 4px;
      color: #666;
    }
    .form-group input, .form-group select {
      width: 100%;
      padding: 8px 10px;
      border: 1px solid #e2d2c3;
      border-radius: 8px;
      box-sizing: border-box;
      font-size: 14px;
      background: #fffdfa;
    }
    .counter {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .counter button {
      width: 30px;
      height: 30px;
      background: #a85827;
      color: white;
      border: none;
      border-radius: 50%;
      cursor: pointer;
      font-weight: bold;
      font-size: 16px;
    }
    .counter button:hover {
      background: #8a431a;
    }
    .summary-box {
      background: #fff9f3;
      padding: 14px;
      border-radius: 12px;
      margin-top: 15px;
      font-size: 14px;
      border: 1px solid #f2e2d2;
    }
    .summary-row {
      display: flex;
      justify-content: space-between;
      margin-bottom: 5px;
      color: #666;
    }
    .summary-row.total {
      font-weight: bold;
      color: #a85827;
      border-top: 1px dashed #d9c4b3;
      padding-top: 8px;
      margin-top: 8px;
      font-size: 17px;
    }
    .btn-submit {
      width: 100%;
      background: #a85827;
      color: white;
      border: none;
      padding: 14px;
      border-radius: 12px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      margin-top: 18px;
      transition: background 0.2s;
      box-shadow: 0 4px 8px rgba(168, 88, 39, 0.2);
    }
    .btn-submit:hover {
      background: #8a431a;
    }
    #order-result {
      display: none;
      margin-top: 20px;
      background: #2d3748;
      color: #e2e8f0;
      padding: 15px;
      border-radius: 10px;
      font-family: monospace;
      font-size: 13px;
      white-space: pre-wrap;
      word-
