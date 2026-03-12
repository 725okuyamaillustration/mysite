# <!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>お申し込みフォーム</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400&family=Noto+Serif+JP:wght@300;400&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    min-height: 100vh;
    background: #F5F4F1;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 40px 16px;
    font-family: 'Cormorant Garamond', 'Noto Serif JP', Georgia, serif;
  }
  .wrap {
    display: flex;
    width: 100%;
    max-width: 820px;
    background: #FFFFFF;
    box-shadow: 0 2px 40px rgba(0,0,0,0.07);
  }
  .sidebar {
    width: 220px;
    min-width: 220px;
    background: #1A1A1A;
    padding: 52px 32px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }
  .side-label {
    font-size: 9px;
    letter-spacing: 0.35em;
    color: #555;
    text-transform: uppercase;
    margin-bottom: 20px;
  }
  .side-title {
    font-size: 26px;
    font-weight: 300;
    color: #FFFFFF;
    line-height: 1.6;
    letter-spacing: 0.05em;
    margin-bottom: 28px;
  }
  .side-line {
    width: 28px;
    height: 1px;
    background: #C0A882;
    margin-bottom: 24px;
  }
  .side-note {
    font-size: 11px;
    color: #777;
    line-height: 2.2;
    letter-spacing: 0.05em;
  }
  .side-footer {
    font-size: 10px;
    color: #444;
    letter-spacing: 0.2em;
  }
  .form-panel {
    flex: 1;
    padding: 52px 44px;
  }
  .section { margin-bottom: 36px; }
  .section-header {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 20px;
  }
  .section-label {
    font-size: 10px;
    letter-spacing: 0.25em;
    color: #AAAAAA;
    text-transform: uppercase;
    white-space: nowrap;
  }
  .section-rule { flex: 1; height: 1px; background: #EBEBEB; }
  .row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .field { margin-bottom: 20px; }
  .field label {
    display: block;
    font-size: 10px;
    letter-spacing: 0.2em;
    color: #AAAAAA;
    text-transform: uppercase;
    margin-bottom: 8px;
  }
  .req { color: #C0A882; }
  .field input, .field textarea {
    width: 100%;
    background: transparent;
    border: none;
    border-bottom: 1px solid #E5E5E5;
    padding: 10px 0;
    font-size: 15px;
    color: #1A1A1A;
    outline: none;
    font-family: inherit;
    transition: border-color 0.25s;
  }
  .field input:focus { border-bottom-color: #C0A882; }
  .field input::placeholder { color: #CCCCCC; }
  textarea {
    width: 100%;
    background: transparent;
    border: 1px solid #E5E5E5 !important;
    padding: 12px 14px !important;
    line-height: 1.8;
    resize: none;
    font-size: 14px;
    color: #1A1A1A;
    font-family: inherit;
    outline: none;
    transition: border-color 0.25s;
  }
  textarea:focus { border-color: #C0A882 !important; }
  textarea::placeholder { color: #CCCCCC; }
  .drop-zone {
    border: 1px dashed #DDDDDD;
    cursor: pointer;
    transition: all 0.25s;
    min-height: 130px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #FAFAFA;
    position: relative;
    overflow: hidden;
  }
  .drop-zone:hover { border-color: #C0A882; }
  .drop-content { text-align: center; padding: 24px 20px; }
  .drop-icon { margin-bottom: 12px; }
  .drop-main { font-size: 13px; color: #777; margin-bottom: 6px; }
  .drop-under { border-bottom: 1px solid #AAAAAA; padding-bottom: 1px; }
  .drop-sub { font-size: 11px; color: #BBBBBB; letter-spacing: 0.08em; }
  .preview-img { width: 100%; max-height: 200px; object-fit: cover; display: block; }
  .btn {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: #1A1A1A;
    color: #FFFFFF;
    border: none;
    padding: 14px 40px;
    font-size: 13px;
    letter-spacing: 0.25em;
    cursor: pointer;
    font-family: inherit;
    transition: background 0.25s;
    margin-top: 8px;
  }
  .btn:hover { background: #C0A882; }
  .privacy {
    font-size: 10px;
    color: #BBBBBB;
    margin-top: 28px;
    letter-spacing: 0.05em;
    line-height: 1.8;
  }
</style>
</head>
<body>
<div class="wrap">
  <div class="sidebar">
    <div>
      <p class="side-label">Application</p>
      <h1 class="side-title">お申し込み<br>フォーム</h1>
      <div class="side-line"></div>
      <p class="side-note">ご入力いただいた情報は<br>厳重に管理いたします。<br>お気軽にお申し込みください。</p>
    </div>
    <p class="side-footer">© 2025 MAISON</p>
  </div>

  <div class="form-panel">
    <form id="appForm">
      <div class="section">
        <div class="section-header">
          <span class="section-label">基本情報</span>
          <div class="section-rule"></div>
        </div>
        <div class="row">
          <div class="field">
            <label>姓 <span class="req">*</span></label>
            <input type="text" placeholder="山田" required>
          </div>
          <div class="field">
            <label>名 <span class="req">*</span></label>
            <input type="text" placeholder="太郎" required>
          </div>
        </div>
        <div class="field">
          <label>フリガナ <span class="req">*</span></label>
          <input type="text" placeholder="ヤマダ タロウ" required>
        </div>
      </div>

      <div class="section">
        <div class="section-header">
          <span class="section-label">連絡先</span>
          <div class="section-rule"></div>
        </div>
        <div class="field">
          <label>メールアドレス <span class="req">*</span></label>
          <input type="email" placeholder="example@email.com" required>
        </div>
        <div class="field">
          <label>電話番号</label>
          <input type="tel" placeholder="090-0000-0000">
        </div>
      </div>

      <div class="section">
        <div class="section-header">
          <span class="section-label">写真</span>
          <div class="section-rule"></div>
        </div>
        <div class="drop-zone" id="dropZone" onclick="document.getElementById('fileInput').click()">
          <div class="drop-content" id="dropContent">
            <div class="drop-icon">
              <svg width="22" height="22" viewBox="0 0 22 22" fill="none">
                <path d="M11 2v12M5 8l6-6 6 6" stroke="#9E9E9E" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M2 16v2a2 2 0 002 2h14a2 2 0 002-2v-2" stroke="#9E9E9E" stroke-width="1.2" stroke-linecap="round"/>
              </svg>
            </div>
            <p class="drop-main">ファイルをドロップ、または<span class="drop-under">選択</span></p>
            <p class="drop-sub">JPG · PNG · WEBP　最大 10MB</p>
          </div>
          <input type="file" id="fileInput" accept="image/*" style="display:none">
        </div>
      </div>

      <div class="section">
        <div class="section-header">
          <span class="section-label">メッセージ</span>
          <div class="section-rule"></div>
        </div>
        <div class="field">
          <textarea rows="4" placeholder="ご要望・ご質問などご自由にお書きください"></textarea>
        </div>
      </div>

      <button type="submit" class="btn">
        送信する
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
          <path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
      <p class="privacy">送信された情報は個人情報保護方針に基づき適切に管理いたします。</p>
    </form>
  </div>
</div>

<script>
  const fileInput = document.getElementById('fileInput');
  const dropZone = document.getElementById('dropZone');
  const dropContent = document.getElementById('dropContent');

  fileInput.addEventListener('change', (e) => showPreview(e.target.files[0]));

  dropZone.addEventListener('dragover', (e) => { e.preventDefault(); dropZone.style.borderColor = '#C0A882'; });
  dropZone.addEventListener('dragleave', () => { dropZone.style.borderColor = '#DDDDDD'; });
  dropZone.addEventListener('drop', (e) => {
    e.preventDefault();
    dropZone.style.borderColor = '#DDDDDD';
    showPreview(e.dataTransfer.files[0]);
  });

  function showPreview(file) {
    if (!file || !file.type.startsWith('image/')) return;
    const reader = new FileReader();
    reader.onload = (e) => {
      dropContent.innerHTML = `<img src="${e.target.result}" class="preview-img">`;
      dropZone.style.border = '1px solid #E5E5E5';
    };
    reader.readAsDataURL(file);
  }

  document.getElementById('appForm').addEventListener('submit', (e) => {
    e.preventDefault();
    document.body.innerHTML = `
      <div style="display:flex;align-items:center;justify-content:center;min-height:100vh;background:#F5F4F1;font-family:'Cormorant Garamond','Noto Serif JP',serif">
        <div style="background:#fff;padding:80px 60px;text-align:center;max-width:400px">
          <svg width="44" height="44" viewBox="0 0 44 44" fill="none">
            <circle cx="22" cy="22" r="21" stroke="#1A1A1A" stroke-width="1"/>
            <path d="M13 22.5l7 7 11-13" stroke="#1A1A1A" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          <h2 style="font-size:20px;font-weight:400;color:#1A1A1A;letter-spacing:0.08em;margin:24px 0 12px">お申し込みありがとうございます</h2>
          <p style="font-size:13px;color:#999;line-height:2;margin-bottom:32px">内容を確認の上、担当者よりご連絡いたします</p>
          <div style="width:40px;height:1px;background:#C0A882;margin:0 auto"></div>
        </div>
      </div>`;
  });
</script>
</body>
</html>
