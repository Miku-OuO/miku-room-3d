初音與鈴互動角色（3D 觸摸版）

・初音模型：Sour式初音ミク Ver.1.02（作者：Sour）→ model/miku（附原作 ReadMe）
・鈴模型：Sour式鏡音リン Future Style Ver.1.21（原作：Sour暄、改造：@xyzxye）→ model/rin（附原作 ReadMe、SourReadMe）
・依原作規約：禁止商業用途、禁止 R-18／政治／宗教用途、不可宣稱是自己製作的模型；重新發布時須附上原作 ReadMe，並標註原作者。
・網址參數：
  ?bg=transparent  透明背景（給 Muse 房間疊在背景上用，這時會隱藏按鈕，作者標示仍保留）
  ?char=miku 或 ?char=rin  指定角色
  ?outfit=Black（初音黑色）、?outfit=SRFSB（鈴黑色）
  ?cs=light  外層網頁是淺色模式時用（預設 dark；iframe 要跟外層一致才會透明）
  ?zoom=1.3  預設放大倍率（0.8～2）
  ?bubble=0 / ?bubble=1  關閉／開啟角色頭上的對話泡泡（透明模式預設關閉）
・角色說話時會用 postMessage 通知外層網頁：{source:'miku-room-3d', type:'say', char, name, text}，外層可以把台詞顯示在自己的對話框。
・操作：點角色＝觸摸反應；左右拖曳＝360 度旋轉；上下拖曳＝從正面到稍微俯視；雙指縮放（電腦用滾輪）；在空白處點兩下＝視角歸位。
・載入完成會送出 {source:'miku-room-3d', type:'ready', char, name, outfit}；失敗會送出 {source:'miku-room-3d', type:'error', char, message}。
