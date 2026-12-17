這個資料夾是「全班共用素材」的放置處（可選）。

【最簡單：不放也可以】
直接打開網站 → 左下角「素材庫」→ 把任何 .glb 拖進去，檔名不限。
這種方式只存在你自己的瀏覽器裡，重新整理也還在。

【想讓全班都看到你的素材】
1. 在網站素材庫匯入 .glb、調好「用途／大小／位置」。
2. 按「匯出配置 manifest.json」。
3. 把 .glb 檔與 manifest.json 一起放進本資料夾，整個網站資料夾重新上傳。
   manifest.json 範例：
   {
     "assets": [
       { "file": "我的角色.glb", "role": "avatar", "scale": 1 },
       { "file": "pine.glb",     "role": "tree",   "scale": 1.2 },
       { "file": "箱子.glb",      "role": "prop",   "x": -16, "z": -8, "rot": 0 }
     ]
   }
   role 可填：avatar（主角）、tree（樹）、lantern（石燈）、pavilion（遠方建築）、
              rock（石頭）、arch（發光拱門）、platform（站點底座）、prop（自由擺放）
   x、z 是場景座標（數學座標 × 2；z 往南為正，所以數學 y = -z/2）。

沒有 manifest.json 時，會自動找 avatar.glb、tree.glb、lantern.glb、pavilion.glb、
rock.glb、arch.glb、platform.glb 這幾個檔名（舊版相容）。
