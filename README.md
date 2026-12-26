# vizerr-skins-cloud

Общий облачный гардероб скинов и плащей для **Aether Launcher** и **Vizerr Launcher** (v2.0.0+).

## Структура репозитория
- `index.json` — словарь активных скинов и плащей по нику игрока (в нижнем регистре): `{ username, skin, skinHash, model, cape, capeHash, rev, updatedAt }`.
- `skins/<nick>.png` — PNG-скины игроков (64×64 / 64×32).
- `capes/<nick>.png` — PNG-плащи игроков (пропорции 2:1).
- `csl/<nick>.json` — статические профили **UniSkinAPI** для мода CustomSkinLoader (приоритет выше SkinsRestorer).
- `csl/textures/<hash>` — неизменяемые текстуры, на которые ссылаются профили UniSkinAPI.

Чтение скинов и плащей работает **без токена** для всех игроков через `raw.githubusercontent.com`.
Запись новых скинов и плащей из лаунчера требует Fine-grained Personal Access Token с правом `Contents: Read and write` **только на этот репозиторий**.