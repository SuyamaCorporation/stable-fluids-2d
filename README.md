# stable-fluids-2d (Stable Fluids 2D / Stam 1999)

## 概要
Jos Stam の Stable Fluids 法 (Real-Time Fluid Dynamics for Games, 1999) に基づく 2D 流体シミュレータ。マウスドラッグで速度場に力を加え、染料を注入。染料色は HSV で時間変化する。視覚装飾用途のみ。

## 機能
- 64×64 グリッドを Canvas 512×512 に拡大表示
- Stam 標準ループ: add_force → diffuse → project → advect → project
- diffuse は Gauss-Seidel 20 反復、project は Jacobi 反復
- マウスドラッグ＝速度入力＋染料注入 (色相は時間変化)
- 既定: dt=0.1、粘性 ν=0.0001、拡散 0.0001
- 境界 0 固定
- Reset / Pause / Resume
- パラメータをスライダで調整、localStorage 保持 (key: app-factory-stable-fluids-2d-v1)

## 技術
- 静的SPA / Tailwind CDN / vanilla JS / Canvas 2D
- 依存ゼロ・ローカル動作・外部 API/フォント不要

## 使い方
1. index.html をブラウザで開く
2. Canvas 上をドラッグして流体を撹拌
3. スライダで dt / 粘性 / 拡散 / 反復回数を調整
4. Pause で停止、Resume で再開、Reset で初期化

## 制約・倫理
- 教育・装飾用途。物理精度は厳密でない (簡略化された Stam 解法)
- 入力データはローカル処理のみ、外部送信なし
- 著作権侵害なし (原論文の概念のみ参照)

## 通番
rank 348 / アプリ工場 2026-06-06 サイクル
