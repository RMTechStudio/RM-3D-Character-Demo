# RM 3D 人物 Demo — 騎士撿金幣

驗證 Chang 2026-12-23 選定的 3D 人物流程：**CC0 素材改＋Mixamo 骨架**。
不程序建模、不自己綁骨架；角色直接用現成 CC0 已綁骨架＋動畫的素材。

## 怎麼玩

需要用 http server 開（瀏覽器擋 `file://` 載入模型）：

```sh
cd rm-3d-character-demo
python3 -m http.server 8765
# 開 http://localhost:8765
```

- 電腦：WASD／方向鍵移動、Shift 奔跑、空白鍵跳躍、拖曳旋轉鏡頭、滾輪縮放
- 手機：左下虛擬搖桿（推到底＝奔跑）、右下跳躍按鈕、拖曳旋轉鏡頭
- 目標：撿完場上 12 枚金幣，HUD 顯示數量與計時

## 流程是怎麼接的（pipeline）

1. **找 CC0 角色**：KayKit Adventurers（CC0，見 CREDITS.md）的 `Knight.glb`。
   一個檔案就含：skinned mesh（網格綁在骨架上）＋內嵌貼圖＋76 個動畫 clip。
   這正是「CC0 素材改」的核心——建模與綁骨架的 token 成本直接歸零。
2. **載入**：Three.js `GLTFLoader` 載 `Knight.glb`，隱藏素材包內建的其他
   武器/盾牌變體節點（保留單手劍＋圓盾）——這就是「改」的部分：挑配件、換貼圖、
   調材質都在這一層做，不碰骨架。
3. **動畫狀態機**：`THREE.AnimationMixer` + clip 名稱對照表（index.html 的 `CLIPS`），
   狀態切換用 `fadeIn/fadeOut` crossfade：
   - 待機 `Idle`、走路 `Walking_A`、奔跑 `Running_A`
   - 跳躍三段：`Jump_Start`（起跳）→ `Jump_Idle`（空中）→ `Jump_Land`（落地）
   - 走/跑 clip 的 `timeScale` 隨移動速度微調，避免腳步滑動感太重。
4. **移動與朝向**：輸入向量以鏡頭方向為基準換算，角色平滑轉向移動方向
   （模型面向 +Z，`rotation.y = atan2(dir.x, dir.z)`），跳躍用簡單重力積分，
   落地觸發 `Jump_Land`。鏡頭第三人稱跟隨＋拖曳 orbit。

## 之後換成真正的 Mixamo 怎麼做

Mixamo（mixamo.com）下載需 Adobe 帳號登入，這一步要 Chang 本人登入操作。
拿到檔案後替換方式：

1. 在 Mixamo 選角色（或上傳自己的 CC0 角色自動綁骨架），挑動作
   （Idle / Walking / Running / Jump），下載格式選 **FBX for Unity** 或 glTF，
   動作下載時勾「In Place」（原地動作，位移由程式控制，跟本 demo 一致）。
2. FBX 需轉 glTF：用 Blender 匯入後匯出 `.glb`（或 `fbx2gltf` 工具），
   把多個動作合併進同一個 `.glb`（Blender 的 NLA/Action 或 gltf-transform）。
3. 把新 `.glb` 放進本資料夾，改 index.html 兩處：
   - 載入檔名（`new GLTFLoader().load('Knight.glb', ...)`）
   - `CLIPS` 對照表改成新檔案裡的 clip 名稱（載入時 console 會印出全部可用
     clip 名稱，找不到的 clip 畫面會跳紅色錯誤訊息列出可用清單，不會靜默失敗）。
4. 注意事項：
   - Mixamo 角色通常面向 +Z、單位公尺，與本 demo 相同；若朝向相反，
     在模型節點加 `rotation.y += Math.PI` 的子節點偏移，不要改移動程式。
   - Mixamo 授權：可用於個人/商業遊戲，但**不可散布原始模型/動作檔本身**；
     所以 Mixamo 版檔案不要放進公開 repo，只放進最終成品。
   - 若只想換動作不換角色（retarget）：Mixamo 動作的骨架命名是
     `mixamorig:Hips` 等，與 KayKit 骨架不同名，不能直接套；
     需在 Blender 用骨架對照表 retarget 後再匯出。實務上「角色＋動作整包換」
     比 retarget 省事，這也是本 demo 的接法。

## 檔案

- `index.html` — 遊戲本體（Three.js 經 CDN，單檔）
- `Knight.glb` — CC0 角色（約 3.5 MB，含 76 個動畫；正式版可用
  gltf-transform 刪掉沒用到的 clip 瘦身）
- `CREDITS.md` — 素材來源與 CC0 授權證據
- `screenshots/` — 本機 headless Chrome 驗證截圖（桌機＋手機 viewport）
