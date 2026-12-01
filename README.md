# Momentum Hook-shot / モメンタム・フックショット

[English](#english) | [日本語](#日本語)

---

## English

A lightweight, high-performance hook-shot data-pack and resource-pack suite (with Bedrock / GeyserMC cross-play support) forked from **chuzume**'s CC BY-SA 4.0 work, optimized for **Purpur 26.3** servers (with **26.3 Fabric** resource-pack support), powered by the **Delta** physics engine.

### Features
- **Momentum-based Pulling:** Uses vector calculations to instantly launch and pull you toward your hook's target while preserving smooth momentum.
- **Lightweight & Optimized:** Stripped down to only the essential physics (`delta`) and hook modules for maximum server performance.
- **Crossbow Integration:** Seamlessly triggers via standard crossbow usage with custom 3D models and sound effects.
- **Bedrock / GeyserMC Cross-Play Ready:** Includes a dedicated Bedrock 3D attachable `.mcpack` and GeyserMC (`format_version: 2`) custom item mappings.

### Included Packages
- **Java Edition Data Pack:** `datapack/Momentum-HookShot-DataPack.zip` (Place in `world/datapacks/`)
- **Java Edition Resource Pack:** `resourcepack/Momentum-HookShot-ResourcePack.zip` (Apply on client or via `server.properties`)
- **Bedrock / GeyserMC Config Pack:** `bedrock/Momentum-HookShot-Geyser-ConfigPack.zip` (Extract into your Geyser plugin directory)

### How to Get the Hook-shot
Run the following command in-game to obtain the weapon:

```mcfunction
/give @s minecraft:crossbow[custom_data={hookshot:true},item_name='{"text":"モメンタム・フックショット","color":"aqua","bold":true}',lore=['{"text":"右クリックで前方に射出し、","color":"gray"}','{"text":"壁やブロックにヒットすると高速牽引します","color":"gray"}']] 1
```

### How to Use
1. **Equip** the **モメンタム・フックショット** in your hand.
2. **Right-click and hold / use** the item to fire the hook in your looking direction.
3. Upon hitting a block or target, you will be pulled toward the anchor point with smooth momentum conservation.

### Bedrock / GeyserMC Support
Running `build_bedrock.ps1` outputs the following files directly under `bedrock/`:
- `bedrock/Momentum-HookShot-Bedrock.mcpack`: 3D resource pack distributed to Bedrock clients (models, animations, textures, and sounds)
- `bedrock/momentum_hookshot.json`: GeyserMC custom item mapping definition (`format_version: 2`)
- `bedrock/Momentum-HookShot-Geyser-ConfigPack.zip`: Combined Geyser config pack structured with `packs/` and `custom_mappings/`

#### GeyserMC (Velocity / Paper) Setup
1. Extract `Momentum-HookShot-Geyser-ConfigPack.zip` directly into your Geyser data directory (e.g., `plugins/Geyser-Velocity/`).
   - For manual placement, place `.mcpack` in `packs/` and `momentum_hookshot.json` in `custom_mappings/` (do **not** put `momentum_hookshot.json` inside `packs/`).
2. In Geyser's `config.yml` (`config-version: 5`), locate the existing `gameplay:` section and set both `enable-custom-content` and `force-resource-packs` to `true` (moved from the root level since `config-version: 5`; do **not** append them at the root level or create a second `gameplay:` section):
   ```yaml
   gameplay:
     enable-custom-content: true
     force-resource-packs: true
   ```
3. Restart Velocity (or the server running Geyser). Geyser will automatically load `custom_mappings/momentum_hookshot.json` on startup and deliver the `.mcpack` to connecting Bedrock clients.

### Credits & Libraries
- **Delta:** BigPapi13 ([GitHub](https://github.com/BigPapi13/Delta))
- **Oh! My Dat!:** Ai-Akaishi ([GitHub](https://github.com/Ai-Akaishi/OhMyDat))
- **MCCMD-ForwardSpread:** ChenCMD ([GitHub](https://github.com/ChenCMD/MCCMD-ForwardSpread))
- **Original Assets & Sound Namespace (`chuzume` / `chuzitems` / `lemudcrab`):** chuzume (ちゅじゅめ) / Original creators (Licensed under CC BY-SA 4.0)

### License
This project is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International Public License (CC BY-SA 4.0)**. See [LICENSE](https://github.com/mifjpn/Momentum-Hook-shot) or [https://creativecommons.org/licenses/by-sa/4.0/](https://creativecommons.org/licenses/by-sa/4.0/) for full terms.

**Summary of Modifications (CC BY-SA 4.0 Section 3(a)(1)(b)):**
- Refactored and stripped down data-pack modules for Purpur 26.3 performance and momentum-based hook-shot physics.
- Added Bedrock Edition 3D attachables, animations, `build_bedrock.ps1`, and GeyserMC (`format_version: 2`) custom item mappings.

---

## 日本語

**Delta** 物理エンジンを採用し、Purpur 26.3 環境向けに最適化された軽量・高パフォーマンスなフックショット用データパック＆リソースパック一式です（Bedrock / GeyserMC クロスプレイ対応）。

### 特徴
- **慣性を活かした高速牽引:** ベクトル計算により、着弾地点へ向かって慣性を保ったまま滑らかかつ高速に牽引します。
- **軽量＆最適化:** サーバー負荷を最小限に抑えるため、物理演算（`delta`）とフック制御に必須のモジュールのみに絞り込んでいます。
- **クロスボウ統合:** クロスボウの標準操作でシームレスに作動し、専用3Dモデルとサウンドエフェクトが連動します。
- **Bedrock / GeyserMC 対応:** 統合版向け3D Attachable（`.mcpack`）および GeyserMC（`format_version: 2`）用カスタムアイテムマッピングを同梱しています。

### 同梱パッケージ
- **Java版データパック:** `datapack/Momentum-HookShot-DataPack.zip`（`world/datapacks/` に配置）
- **Java版リソースパック:** `resourcepack/Momentum-HookShot-ResourcePack.zip`（クライアント適用または `server.properties` で配信）
- **Bedrock / GeyserMC 設定パック:** `bedrock/Momentum-HookShot-Geyser-ConfigPack.zip`（Geyser プラグインフォルダ直下に展開）

### フックショットの入手方法
ゲーム内で以下のコマンドを実行して取得します。

```mcfunction
/give @s minecraft:crossbow[custom_data={hookshot:true},item_name='{"text":"モメンタム・フックショット","color":"aqua","bold":true}',lore=['{"text":"右クリックで前方に射出し、","color":"gray"}','{"text":"壁やブロックにヒットすると高速牽引します","color":"gray"}']] 1
```

### 使い方
1. **モメンタム・フックショット** を手に装備します。
2. **右クリック（長押し／使用）** で視線方向にフックを射出します。
3. 壁やブロックにヒットすると、着弾地点へ向かって慣性を維持したまま高速牽引されます。

<!-- GEYSER-CONFIG-PACK-DOCS -->
### Bedrock / GeyserMC 対応（Geyser用設定パック）
`build_bedrock.ps1` を実行すると、`bedrock/` ディレクトリ直下に以下のファイルが出力されます。

- `bedrock/Momentum-HookShot-Bedrock.mcpack` : 統合版クライアント配信用3Dリソースパック（見た目・アニメーション・サウンド）
- `bedrock/momentum_hookshot.json` : GeyserMC サーバー用カスタムアイテムマッピング定義（`format_version: 2`）
- `bedrock/Momentum-HookShot-Geyser-ConfigPack.zip` : 上記2つをGeyserのフォルダ構成（`packs/` と `custom_mappings/`）でまとめた **Geyser用設定パック**

#### GeyserMC（Velocity / Paper）への導入手順
1. `Momentum-HookShot-Geyser-ConfigPack.zip` を Geyser のデータフォルダ（例: `plugins/Geyser-Velocity/`）直下に展開します。
   - 個別に配置する場合は、`.mcpack` を `packs/` へ、`momentum_hookshot.json` を `custom_mappings/` へ配置します（`momentum_hookshot.json` を `packs/` には置かないでください）。
2. Geyser の `config.yml`（`config-version: 5` 以降）にある既存の `gameplay:` セクション内で、以下の2項目を `true` に変更します（※`config-version: 4` 以前と異なりルート直下ではありません。ファイル末尾への追記や `gameplay:` セクションの重複作成は行わないでください）。
   ```yaml
   gameplay:
     enable-custom-content: true
     force-resource-packs: true
   ```
3. Velocity（またはGeyser稼働サーバー）を再起動すると、Geyserが起動時に `custom_mappings/momentum_hookshot.json` を自動読込し、接続した統合版クライアントへカスタムアイテム定義と `.mcpack` を自動配信します。

### クレジット・使用ライブラリ
- **Delta:** BigPapi13様 ([GitHub](https://github.com/BigPapi13/Delta))
- **Oh! My Dat!:** 赤石愛様 ([GitHub](https://github.com/Ai-Akaishi/OhMyDat))
- **MCCMD-ForwardSpread:** ちぇん様 ([GitHub](https://github.com/ChenCMD/MCCMD-ForwardSpread))
- **アセット・サウンドネームスペース（`chuzume` / `chuzitems` / `lemudcrab`）:** chuzume (ちゅじゅめ) / 各原著作者様（CC BY-SA 4.0）

### ライセンス
本プロジェクトは **クリエイティブ・コモンズ 表示 - 継承 4.0 国際 パブリック・ライセンス（CC BY-SA 4.0）** の下で提供されています。全文は [LICENSE](https://github.com/mifjpn/Momentum-Hook-shot) または [https://creativecommons.org/licenses/by-sa/4.0/deed.ja](https://creativecommons.org/licenses/by-sa/4.0/deed.ja) を参照してください。

**主な改変内容（CC BY-SA 4.0 第3条(a)(1)(b)に基づく表示）:**
- Purpur 26.3 環境でのパフォーマンス最適化および慣性フックショット物理演算向けにデータパック構成を再構築・軽量化
- Bedrock Edition 向け3D Attachable・アニメーション・ビルドスクリプト（`build_bedrock.ps1`）および GeyserMC（`format_version: 2`）カスタムアイテムマッピングを追加