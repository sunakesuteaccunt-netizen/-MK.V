<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>すなけ字幕変換ツール MK.IV</title>
  <link rel="stylesheet" href="style.css">
  <script src="script.js" defer></script>
</head>
<body>
  <main class="app">
    <header class="app-header">
      <h1>すなけ字幕変換ツール MK.IV</h1>
      <p>字幕を配置し、音声・動画に合わせて編集できます。</p>
    </header>

    <div class="workspace">

      <!-- 左：ファイル操作・表示時間・レイヤー一覧 -->
      <aside class="left-panel">

        <section id="mediaControls" class="compact-panel">
          <h2>音声・動画</h2>

          <label for="mediaFileInput">ファイルを選択</label>
          <input
            id="mediaFileInput"
            type="file"
            accept="audio/*,audio/mpeg,audio/mp3,.mp3,.m4a,.wav,.ogg,.aac,.flac,video/mp4,.mp4,video/webm,video/quicktime"
          >

          <p id="mediaFileName">音声・動画は読み込まれていません。</p>

          <button id="clearMediaButton" type="button">
            読み込み解除
          </button>

          <audio id="audioPlayer" controls hidden></audio>
        </section>

        <section id="exportControls" class="compact-panel">
          <h2>字幕を書き出す</h2>

          <label for="exportFileName">ファイル名</label>
          <input
            id="exportFileName"
            type="text"
            value="字幕"
            maxlength="100"
          >

          <div class="button-row">
            <button id="exportVttButton" type="button">VTT保存</button>
            <button id="exportYttButton" type="button">YTT保存</button>
          </div>
        </section>

        <section id="fileControls" class="compact-panel">
          <h2>作品データ</h2>

          <div class="button-row">
            <button id="saveButton" type="button">作品を保存</button>
            <button id="loadButton" type="button">作品を読み込む</button>
          </div>

          <input
            id="fileInput"
            type="file"
            accept=".json,application/json"
            hidden
          >
        </section>

        <!-- レイヤー一覧の上に移動した「表示時間」 -->
        <section id="layerTimeControls" class="editor-card compact-panel">
          <div class="panel-heading">
            <h3>表示時間</h3>
            <button id="applyLayerTimeButton" type="button">
              表示時間を反映
            </button>
          </div>

          <div class="field-grid">
            <div>
              <label for="startTime">開始（秒）</label>
              <div class="number-input-with-arrows">
                <input
                  id="startTime"
                  type="number"
                  min="0"
                  step="0.1"
                  value="0"
                >
                <div class="number-arrow-buttons">
                  <button
                    id="startTimeDownButton"
                    type="button"
                    aria-label="開始時間を0.1秒減らす"
                    title="0.1秒減らす"
                  >◀</button>
                  <button
                    id="startTimeUpButton"
                    type="button"
                    aria-label="開始時間を0.1秒増やす"
                    title="0.1秒増やす"
                  >▶</button>
                </div>
              </div>
            </div>

            <div>
              <label for="endTime">終了（秒）</label>
              <div class="number-input-with-arrows">
                <input
                  id="endTime"
                  type="number"
                  min="0.1"
                  step="0.1"
                  value="2"
                >
                <div class="number-arrow-buttons">
                  <button
                    id="endTimeDownButton"
                    type="button"
                    aria-label="終了時間を0.1秒減らす"
                    title="0.1秒減らす"
                  >◀</button>
                  <button
                    id="endTimeUpButton"
                    type="button"
                    aria-label="終了時間を0.1秒増やす"
                    title="0.1秒増やす"
                  >▶</button>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section id="layerControls" class="layer-panel">
          <div class="panel-heading">
            <h2>レイヤー一覧</h2>
            <button id="addLayerButton" type="button">＋ 追加</button>
          </div>

          <p class="help-text">
            レイヤーを選択して字幕を編集します。
          </p>

          <div id="layerList">
            <p>まだレイヤーはありません。</p>
          </div>
        </section>

      </aside>

      <!-- 右：プレビューと字幕編集 -->
      <div class="right-panel">

        <!-- 右上：プレビュー -->
        <section id="editorControls" class="preview-panel">
          <div class="panel-heading">
            <h2>プレビュー</h2>
            <p class="help-text">字幕をドラッグして位置を調整</p>
          </div>

          <div id="preview" aria-label="字幕の配置プレビュー">
            <video id="videoPreview" playsinline hidden></video>
            <p id="previewGuide">レイヤーを選択してください</p>
          </div>
        </section>

        <!-- プレビュー再生バー（コンパクト化・配置調整可能） -->
        <section id="previewPlaybackBar" aria-label="再生操作">
          <div class="playback-info">
            <p id="playbackTime">0.0秒 / 0.0秒</p>

            <div id="previewPlaybackButtons">
              <button id="playButton" type="button" aria-label="再生">▶️</button>
              <button id="stopButton" type="button" aria-label="停止">⏹️</button>
            </div>
          </div>

          <input
            id="playbackProgress"
            type="range"
            min="0"
            max="100"
            step="0.1"
            value="0"
            aria-label="再生位置"
          >
        </section>

        <!-- 右下：字幕の編集 -->
        <section id="subtitleEditor" class="subtitle-editor">
          <div class="editor-toolbar">
            <h2>字幕編集</h2>

            <div id="layerNavigation" class="button-row">
              <button id="previousLayerButton" type="button">
                ← 前のレイヤー
              </button>
              <button id="nextLayerButton" type="button">
                次のレイヤー →
              </button>
            </div>

            <div id="historyControls" class="button-row">
              <button id="undoButton" type="button" disabled>
                ↶ 取り消し
              </button>
              <button id="redoButton" type="button" disabled>
                ↷ やり直し
              </button>
            </div>
          </div>

          <div class="editor-layout">
            <!-- 左側：文章の位置 ＋ 文章を編集 -->
            <div class="editor-left-column">
              <section id="selectedTextControls" class="editor-card">
                <div class="card-heading">
                  <h3>文章の位置</h3>
                </div>

                <div class="field-grid">
                  <div>
                    <label for="positionX">横位置（%）</label>
                    <div class="number-input-with-arrows">
                      <input
                        id="positionX"
                        type="number"
                        min="0"
                        max="100"
                        step="1"
                        value="50"
                      >
                      <div class="number-arrow-buttons">
                        <button
                          id="positionXDownButton"
                          type="button"
                          aria-label="横位置を1％減らす"
                          title="1％減らす"
                        >◀</button>
                        <button
                          id="positionXUpButton"
                          type="button"
                          aria-label="横位置を1％増やす"
                          title="1％増らす"
                        >▶</button>
                      </div>
                    </div>
                  </div>

                  <div>
                    <label for="positionY">縦位置（%）</label>
                    <div class="number-input-with-arrows">
                      <input
                        id="positionY"
                        type="number"
                        min="0"
                        max="100"
                        step="1"
                        value="50"
                      >
                      <div class="number-arrow-buttons">
                        <button
                          id="positionYDownButton"
                          type="button"
                          aria-label="縦位置を1％減らす"
                          title="1％減らす"
                        >◀</button>
                        <button
                          id="positionYUpButton"
                          type="button"
                          aria-label="縦位置を1％増やす"
                          title="1％増らす"
                        >▶</button>
                      </div>
                    </div>
                  </div>
                </div>
              </section>

              <section id="textControls" class="editor-card">
                <div class="card-heading">
                  <h3>文章を編集</h3>
                  <div class="button-row">
                    <button id="applyTextButton" type="button" disabled>
                      文章を反映
                    </button>
                    <button id="addTextButton" type="button">
                      ＋ 文章を追加
                    </button>
                  </div>
                </div>

                <label for="textInput">編集する文章</label>
                <textarea
                  id="textInput"
                  rows="2"
                  placeholder="選択した字幕の文章を編集"
                ></textarea>
              </section>
            </div>

            <!-- 右側：文字のスタイル・文字のフォント・このレイヤーの文章一覧 -->
            <div class="editor-right-column">
              <div class="style-font-row">
                <section id="sizeControls" class="editor-card compact-number-card">
                  <div class="card-heading">
                    <h3>文字のスタイル</h3>
                  </div>

                  <div class="style-fields">
                    <div>
                      <label for="fontSize">サイズ</label>
                      <input
                        id="fontSize"
                        type="number"
                        min="25"
                        max="300"
                        step="5"
                        value="100"
                        class="compact-number-input"
                      >
                    </div>

                    <div>
                      <label for="fontColor">文字色</label>
                      <div class="color-row">
                        <input id="fontColor" type="color" value="#ffffff">
                        <span id="fontColorValue">#FFFFFF</span>
                      </div>
                    </div>
                  </div>
                </section>

                <section id="fontControls" class="editor-card">
                  <div class="card-heading">
                    <h3>文字のフォント</h3>
                  </div>

                  <div class="font-controls-body">
                    <div class="fs-field">
                      <label for="fontFsSelect">fs</label>
                      <select id="fontFsSelect" aria-label="フォントスタイル fs (0〜7)">
                        <option value="0">0</option>
                        <option value="1">1</option>
                        <option value="2">2</option>
                        <option value="3" selected>3</option>
                        <option value="4">4</option>
                        <option value="5">5</option>
                        <option value="6">6</option>
                        <option value="7">7</option>
                      </select>
                    </div>

                    <div class="format-toggle-group" role="group" aria-label="文字装飾">
                      <button
                        id="boldToggleButton"
                        type="button"
                        class="format-toggle-button"
                        aria-pressed="false"
                        title="太字 (B)"
                      >B</button>
                      <button
                        id="italicToggleButton"
                        type="button"
                        class="format-toggle-button"
                        aria-pressed="false"
                        title="イタリック (I)"
                      >I</button>
                      <button
                        id="underlineToggleButton"
                        type="button"
                        class="format-toggle-button"
                        aria-pressed="false"
                        title="下線 (U)"
                      >U</button>
                      <button
                        id="strikeToggleButton"
                        type="button"
                        class="format-toggle-button"
                        aria-pressed="false"
                        title="訂正線 (S)"
                      >S</button>
                    </div>
                  </div>
                </section>
              </div>

              <section id="textListControls" class="editor-card text-list-card">
                <div class="card-heading">
                  <h3>このレイヤーの文章一覧</h3>
                </div>
                <div id="textList">
                  <p>レイヤーを選択してください。</p>
                </div>
              </section>
            </div>
          </div>
        </section>

      </div>
    </div>

    <p id="status" role="status">準備中...</p>
  </main>
  <script>
    if ("serviceWorker" in navigator) {
      window.addEventListener("load", () => {
        navigator.serviceWorker.register("./sw.js");
      });
    }
  </script>
</body>
</html>
