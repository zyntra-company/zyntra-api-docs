# Zyntra API — Documentação Oficial

Total de rotas registradas: 799

## Autenticação
- Header `x-api-key: zyn_...`
- Header `Authorization: Bearer zyn_...`

## Inteligência Artificial (86)

Chat, geração de texto, resumo, tradução, código, imagens e síntese de voz.

| Método | Endpoint | Estado | Parâmetros |
| --- | --- | --- | --- |
| GET | /v1/ai/agent | Online | prompt*, q |
| POST | /v1/ai/agent/orchestrator | Online | prompt*, q |
| GET | /v1/ai/aira | Online | prompt*, q |
| GET | /v1/ai/architect | Online | prompt*, q |
| POST | /v1/ai/audio/summarize | Online | audio_url, url, audio_base64, base64, format, language, style |
| GET | /v1/ai/bela | Online | prompt*, q |
| GET | /v1/ai/chat | Online | prompt*, q |
| GET | /v1/ai/claude | Online | prompt*, q |
| GET | /v1/ai/code | Online | prompt*, q |
| GET | /v1/ai/code/explain | Online | prompt*, q |
| GET | /v1/ai/coder | Online | prompt*, q |
| GET | /v1/ai/cook | Online | prompt*, q |
| GET | /v1/ai/copilot | Online | prompt*, q |
| GET | /v1/ai/copywriter | Online | prompt*, q |
| GET | /v1/ai/correct | Online | prompt*, q |
| GET | /v1/ai/debug | Online | prompt*, q |
| GET | /v1/ai/decider | Online | prompt*, q |
| GET | /v1/ai/deepseek | Online | prompt*, q |
| GET | /v1/ai/devops | Online | prompt*, q |
| GET | /v1/ai/evaluator | Online | prompt*, q |
| GET | /v1/ai/explain | Online | prompt*, q |
| GET | /v1/ai/fish | Online | text*, q, prompt, voice, format, response_format |
| GET | /v1/ai/fitness | Online | prompt*, q |
| GET | /v1/ai/gamer | Online | prompt*, q |
| GET | /v1/ai/gemini | Online | prompt*, q |
| GET | /v1/ai/geminipro | Online | prompt*, q |
| GET | /v1/ai/gemma4 | Online | prompt*, q |
| GET | /v1/ai/gemmalite | Online | prompt*, q |
| GET | /v1/ai/glm | Online | prompt, q, text, image_url, image, video_url, video |
| POST | /v1/ai/glm | Online | prompt, q, text, image_url, image, video_url, video |
| GET | /v1/ai/glm5 | Online | prompt*, q |
| GET | /v1/ai/glmlatest | Online | prompt*, q |
| GET | /v1/ai/gpt | Online | prompt*, q |
| GET | /v1/ai/grok | Online | prompt*, q |
| GET | /v1/ai/image | Online | prompt*, q |
| GET | /v1/ai/image/anime | Online | prompt*, q |
| GET | /v1/ai/image/animeia | Online | prompt*, q |
| GET | /v1/ai/image/cartoon | Online | prompt*, q |
| GET | /v1/ai/image/logo | Online | text*, q |
| GET | /v1/ai/image/logosnow | Online | prompt*, q |
| GET | /v1/ai/image/processors | Online | — |
| GET | /v1/ai/json | Online | prompt*, q |
| GET | /v1/ai/kimi | Online | prompt, q, text, image_url, image, video_url, video |
| POST | /v1/ai/kimi | Online | prompt, q, text, image_url, image, video_url, video |
| GET | /v1/ai/legal | Online | prompt*, q |
| GET | /v1/ai/lightning | Online | prompt*, q |
| GET | /v1/ai/luma | Online | prompt*, q |
| GET | /v1/ai/math | Online | prompt*, q |
| POST | /v1/ai/memory | Online | session_id*, sessionId, id, prompt*, q, message, system, reset |
| GET | /v1/ai/memory | Online | session_id*, sessionId, id, prompt*, q, message, system, reset |
| DELETE | /v1/ai/memory | Online | session_id*, sessionId, id |
| GET | /v1/ai/meta | Online | prompt*, q |
| GET | /v1/ai/minimax | Online | prompt, q, text, image_url, image, video_url, video |
| POST | /v1/ai/minimax | Online | prompt, q, text, image_url, image, video_url, video |
| GET | /v1/ai/mistral | Online | prompt*, q |
| GET | /v1/ai/models | Online | — |
| GET | /v1/ai/nemotron | Online | prompt*, q |
| POST | /v1/ai/omni | Online | prompt, q, image_url, image, video_url, video, audio_url, audio, audio_base64, audio_format, mode |
| GET | /v1/ai/perplexity | Online | prompt*, q |
| GET | /v1/ai/professor | Online | prompt*, q |
| GET | /v1/ai/promptgen | Online | prompt*, q |
| GET | /v1/ai/qwen | Online | prompt, q, text, image_url, image, video_url, video |
| POST | /v1/ai/qwen | Online | prompt, q, text, image_url, image, video_url, video |
| GET | /v1/ai/qwencoder | Online | prompt, q, text, image_url, image, video_url, video |
| POST | /v1/ai/qwencoder | Online | prompt, q, text, image_url, image, video_url, video |
| GET | /v1/ai/researcher | Online | prompt*, q |
| GET | /v1/ai/reviewer | Online | prompt*, q |
| GET | /v1/ai/roast | Online | prompt*, q |
| GET | /v1/ai/rpg | Online | prompt*, q |
| GET | /v1/ai/sales | Online | prompt*, q |
| GET | /v1/ai/sec | Online | prompt*, q |
| GET | /v1/ai/seo | Online | prompt*, q |
| GET | /v1/ai/social | Online | prompt*, q |
| GET | /v1/ai/sql | Online | prompt*, q |
| GET | /v1/ai/status | Online | — |
| GET | /v1/ai/story | Online | prompt*, q |
| GET | /v1/ai/summarize | Online | prompt*, q |
| GET | /v1/ai/translate | Online | prompt*, q |
| GET | /v1/ai/tts | Online | text*, q, voice |
| POST | /v1/ai/voice-assistant | Online | prompt*, q, model, voice, format |
| GET | /v1/ai/website | Online | prompt*, q |
| GET | /v1/ai/yi | Online | prompt, q, text, image_url, image, video_url, video |
| POST | /v1/ai/yi | Online | prompt, q, text, image_url, image, video_url, video |
| POST | /v1/ai/zyntra | Online | prompt, q, message, text, image_url, image, img, video_url, video, audio_url, audio, audio_base64, audio_format, session_id, sessionId, id, reset, platform, origem, mode |
| GET | /v1/ai/zyntra | Online | prompt, q, message, text, image_url, image, img, video_url, video, audio_url, audio, audio_base64, audio_format, session_id, sessionId, id, reset, platform, origem, mode |
| DELETE | /v1/ai/zyntra | Online | session_id*, sessionId, session_id |

## Downloads & Mídia (42)

Processamento e consulta de mídia e arquivos, respeitando termos e direitos aplicáveis.

| Método | Endpoint | Estado | Parâmetros |
| --- | --- | --- | --- |
| ALL | /v1/downloader-file/file | Online | url*, link, q, url, link, q, raw, stream, raw, stream |
| GET | /v1/downloader/happymod | Online | url* |
| GET | /v1/downloader/mediafire | Online | url* |
| GET | /v1/downloader/search | Online | q*, query, nome, search |
| GET | /v1/downloader/status | Online | — |
| GET | /v1/instagram/download | Online | url*, link |
| GET | /v1/instagram/download/v2 | Online | url*, link |
| GET | /v1/instagram/info | Online | q*, username, user, url, link |
| POST | /v1/instagram/info | Online | q*, username, user, url, link |
| GET | /v1/instagram/status | Online | — |
| GET | /v1/tiktok/audio | Online | url*, link |
| GET | /v1/tiktok/download | Online | url*, link |
| GET | /v1/tiktok/download/v2 | Online | url*, link |
| GET | /v1/tiktok/search | Online | q*, query, username, search |
| GET | /v1/tiktok/status | Online | — |
| GET | /v1/tiktok/user | Online | username*, user, q |
| GET | /v1/youtube/audio | Online | q*, url |
| GET | /v1/youtube/audio/bronxys | Online | q* |
| GET | /v1/youtube/audio/direct | Online | q* |
| GET | /v1/youtube/audio/document | Online | q* |
| GET | /v1/youtube/audio/mix | Online | q* |
| GET | /v1/youtube/audio/play3 | Online | q* |
| GET | /v1/youtube/audio/yt-mp3 | Online | q*, query, url, link, text, id, dl, download, raw |
| POST | /v1/youtube/audio/yt-mp3 | Online | q*, query, url, link, text, id, dl, download, raw |
| GET | /v1/youtube/audio/yt-mp3-v2 | Online | q*, query, url, link, text, id, dl, download, raw |
| POST | /v1/youtube/audio/yt-mp3-v2 | Online | q*, query, url, link, text, id, dl, download, raw |
| GET | /v1/youtube/channel | Online | q* |
| GET | /v1/youtube/search | Online | q* |
| GET | /v1/youtube/status | Online | — |
| GET | /v1/youtube/video | Online | q*, url |
| GET | /v1/youtube/video/yt-mp4 | Online | q*, query, url, link, text, id, dl, download, raw, quality |
| POST | /v1/youtube/video/yt-mp4 | Online | q*, query, url, link, text, id, dl, download, raw, quality |
| GET | /v1/youtube/video/yt-mp4-v2 | Online | q*, query, url, link, text, id, dl, download, raw, quality |
| POST | /v1/youtube/video/yt-mp4-v2 | Online | q*, query, url, link, text, id, dl, download, raw, quality |
| GET | /v1/youtube/yt-mp3 | Online | q*, query, url, link, text, id, dl, download, raw |
| POST | /v1/youtube/yt-mp3 | Online | q*, query, url, link, text, id, dl, download, raw |
| GET | /v1/youtube/yt-mp3-v2 | Online | q*, query, url, link, text, id, dl, download, raw |
| POST | /v1/youtube/yt-mp3-v2 | Online | q*, query, url, link, text, id, dl, download, raw |
| GET | /v1/youtube/yt-mp4 | Online | q*, query, url, link, text, id, dl, download, raw, quality |
| POST | /v1/youtube/yt-mp4 | Online | q*, query, url, link, text, id, dl, download, raw, quality |
| GET | /v1/youtube/yt-mp4-v2 | Online | q*, query, url, link, text, id, dl, download, raw, quality |
| POST | /v1/youtube/yt-mp4-v2 | Online | q*, query, url, link, text, id, dl, download, raw, quality |

## Canvas & Imagens (300)

Geração e composição de logos estilizadas, figurinhas e recursos visuais.

| Método | Endpoint | Estado | Parâmetros |
| --- | --- | --- | --- |
| POST | /v1/canvas/animated/achievement | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/achievement | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/announcement | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/announcement | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/artist | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/artist | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/attp | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/attp | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/background | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/background | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/banner | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/banner | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/card | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/card | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/certificate | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/certificate | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/character | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/character | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/countdown | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/countdown | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/duo | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/duo | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/friendship | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/friendship | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/games/achievement | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/games/achievement | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/goodbye | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/goodbye | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/invitation | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/invitation | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/leaderboard | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/leaderboard | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/levelup | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/levelup | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/logo | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/logo | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/music | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/music | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/neon | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/neon | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/nowplaying | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/nowplaying | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/particles | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/particles | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/playlist | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/playlist | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/podium | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/podium | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/profile | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/profile | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/ranking | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/ranking | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/retrospective | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/retrospective | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/status | Online | — |
| POST | /v1/canvas/animated/thumbnail | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/thumbnail | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/victory | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/victory | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/vip | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/vip | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/visualizer | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/visualizer | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/animated/welcome | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| GET | /v1/canvas/animated/welcome | Online | format, width, height, duration, fps, quality, loop, effect, animation, theme, title, subtitle, text, username, avatarUrl, backgroundUrl, raw |
| POST | /v1/canvas/aniversario | Online | — |
| GET | /v1/canvas/aniversario | Online | — |
| POST | /v1/canvas/attp | Online | — |
| GET | /v1/canvas/attp | Online | — |
| POST | /v1/canvas/brand/anuncio2 | Online | — |
| GET | /v1/canvas/brand/anuncio2 | Online | — |
| POST | /v1/canvas/brand/banner | Online | title*, name, variant, subtitle, description, ctaText, primaryColor, accentColor, font |
| POST | /v1/canvas/brand/banner2 | Online | — |
| GET | /v1/canvas/brand/banner2 | Online | — |
| POST | /v1/canvas/brand/card | Online | — |
| GET | /v1/canvas/brand/card | Online | — |
| POST | /v1/canvas/brand/logo | Online | name*, title, mode, slogan, category, primaryColor, accentColor, font |
| POST | /v1/canvas/brand/logogamer | Online | — |
| GET | /v1/canvas/brand/logogamer | Online | — |
| POST | /v1/canvas/brand/thumbnail | Online | — |
| GET | /v1/canvas/brand/thumbnail | Online | — |
| POST | /v1/canvas/brand/wallpaper2 | Online | — |
| GET | /v1/canvas/brand/wallpaper2 | Online | — |
| GET | /v1/canvas/catalog | Online | — |
| POST | /v1/canvas/events/attendance | Online | — |
| GET | /v1/canvas/events/attendance | Online | — |
| POST | /v1/canvas/events/bracket | Online | — |
| GET | /v1/canvas/events/bracket | Online | — |
| POST | /v1/canvas/events/calendar | Online | — |
| GET | /v1/canvas/events/calendar | Online | — |
| POST | /v1/canvas/events/certificate | Online | — |
| GET | /v1/canvas/events/certificate | Online | — |
| POST | /v1/canvas/events/countdown | Online | — |
| GET | /v1/canvas/events/countdown | Online | — |
| POST | /v1/canvas/events/invitation | Online | — |
| GET | /v1/canvas/events/invitation | Online | — |
| POST | /v1/canvas/events/podium | Online | — |
| GET | /v1/canvas/events/podium | Online | — |
| POST | /v1/canvas/events/result | Online | — |
| GET | /v1/canvas/events/result | Online | — |
| POST | /v1/canvas/events/schedule | Online | — |
| GET | /v1/canvas/events/schedule | Online | — |
| POST | /v1/canvas/games/forca | Online | — |
| GET | /v1/canvas/games/forca | Online | — |
| POST | /v1/canvas/games/memory | Online | action, playerName |
| POST | /v1/canvas/games/quiz | Online | — |
| GET | /v1/canvas/games/quiz | Online | — |
| POST | /v1/canvas/games/roulette | Online | items*, options, participantes, title, accentColor |
| POST | /v1/canvas/games/scoreboard | Online | entries*, ranking, title, accentColor |
| POST | /v1/canvas/games/tictactoe | Online | action, playerX, playerO |
| POST | /v1/canvas/games/velha | Online | — |
| GET | /v1/canvas/games/velha | Online | — |
| POST | /v1/canvas/games/wordle | Online | — |
| GET | /v1/canvas/games/wordle | Online | — |
| GET | /v1/canvas/happy2027 | Online | name, photo_url, message, theme |
| GET | /v1/canvas/history | Online | limit |
| POST | /v1/canvas/jokenpo | Online | — |
| GET | /v1/canvas/jokenpo | Online | — |
| POST | /v1/canvas/messages/announcement | Online | title*, titulo, message*, mensagem |
| POST | /v1/canvas/messages/conquistas | Online | — |
| GET | /v1/canvas/messages/conquistas | Online | — |
| POST | /v1/canvas/messages/goodbye | Online | username*, user, nome, groupName, grupo, subtitle, mensagem, memberCount, membros, avatarUrl, avatar, avatarBase64, avatar_base64, backgroundUrl, background, backgroundBase64, background_base64, primaryColor, accentColor, font |
| POST | /v1/canvas/messages/group-info | Online | groupName*, name, description, memberCount, adminCount, owner, primaryColor, accentColor, font |
| POST | /v1/canvas/messages/grupo | Online | — |
| GET | /v1/canvas/messages/grupo | Online | — |
| POST | /v1/canvas/messages/mensagens | Online | — |
| GET | /v1/canvas/messages/mensagens | Online | — |
| POST | /v1/canvas/messages/profile | Online | username*, nome, tag, bio, level, xp, maxXp, rank, coins, avatarUrl, primaryColor, accentColor, font |
| POST | /v1/canvas/messages/ranking | Online | — |
| GET | /v1/canvas/messages/ranking | Online | — |
| POST | /v1/canvas/messages/welcome | Online | username*, user, nome, groupName, grupo, subtitle, mensagem, memberCount, membros, avatarUrl, avatar, avatarBase64, avatar_base64, backgroundUrl, background, backgroundBase64, background_base64, primaryColor, accentColor, font |
| POST | /v1/canvas/messages/xp | Online | — |
| GET | /v1/canvas/messages/xp | Online | — |
| POST | /v1/canvas/moderation/actions | Online | — |
| GET | /v1/canvas/moderation/actions | Online | — |
| POST | /v1/canvas/moderation/activity | Online | — |
| GET | /v1/canvas/moderation/activity | Online | — |
| POST | /v1/canvas/moderation/dashboard | Online | — |
| GET | /v1/canvas/moderation/dashboard | Online | — |
| POST | /v1/canvas/moderation/ranking | Online | — |
| GET | /v1/canvas/moderation/ranking | Online | — |
| POST | /v1/canvas/moderation/report | Online | — |
| GET | /v1/canvas/moderation/report | Online | — |
| POST | /v1/canvas/moderation/warnings | Online | — |
| GET | /v1/canvas/moderation/warnings | Online | — |
| POST | /v1/canvas/moderation/weekly | Online | — |
| GET | /v1/canvas/moderation/weekly | Online | — |
| POST | /v1/canvas/music/artista | Online | — |
| GET | /v1/canvas/music/artista | Online | — |
| POST | /v1/canvas/music/now-playing | Online | title*, musica, artist*, artista, album, platform, coverUrl, cover, durationSec, progressSec, primaryColor, accentColor, font |
| POST | /v1/canvas/music/nowplaying2 | Online | — |
| GET | /v1/canvas/music/nowplaying2 | Online | — |
| POST | /v1/canvas/music/playlist | Online | playlistName*, title, tracks, curator, totalDuration, primaryColor, accentColor, font |
| POST | /v1/canvas/music/playlist2 | Online | — |
| GET | /v1/canvas/music/playlist2 | Online | — |
| POST | /v1/canvas/music/topmusicas | Online | — |
| GET | /v1/canvas/music/topmusicas | Online | — |
| POST | /v1/canvas/planos | Online | — |
| GET | /v1/canvas/planos | Online | — |
| POST | /v1/canvas/rpg/adventure | Online | — |
| GET | /v1/canvas/rpg/adventure | Online | — |
| POST | /v1/canvas/rpg/character | Online | — |
| GET | /v1/canvas/rpg/character | Online | — |
| POST | /v1/canvas/rpg/guild | Online | — |
| GET | /v1/canvas/rpg/guild | Online | — |
| POST | /v1/canvas/rpg/inventory | Online | — |
| GET | /v1/canvas/rpg/inventory | Online | — |
| POST | /v1/canvas/rpg/market | Online | — |
| GET | /v1/canvas/rpg/market | Online | — |
| POST | /v1/canvas/rpg/missions | Online | — |
| GET | /v1/canvas/rpg/missions | Online | — |
| POST | /v1/canvas/rpg/reward | Online | — |
| GET | /v1/canvas/rpg/reward | Online | — |
| POST | /v1/canvas/rpg/shop | Online | — |
| GET | /v1/canvas/rpg/shop | Online | — |
| POST | /v1/canvas/rpg/skills | Online | — |
| GET | /v1/canvas/rpg/skills | Online | — |
| POST | /v1/canvas/social/achievement | Online | — |
| GET | /v1/canvas/social/achievement | Online | — |
| POST | /v1/canvas/social/compare | Online | — |
| GET | /v1/canvas/social/compare | Online | — |
| POST | /v1/canvas/social/duo | Online | — |
| GET | /v1/canvas/social/duo | Online | — |
| POST | /v1/canvas/social/friendship | Online | — |
| GET | /v1/canvas/social/friendship | Online | — |
| POST | /v1/canvas/social/presentation | Online | — |
| GET | /v1/canvas/social/presentation | Online | — |
| POST | /v1/canvas/social/profile | Online | — |
| GET | /v1/canvas/social/profile | Online | — |
| POST | /v1/canvas/social/retrospective | Online | — |
| GET | /v1/canvas/social/retrospective | Online | — |
| POST | /v1/canvas/social/thanks | Online | — |
| GET | /v1/canvas/social/thanks | Online | — |
| POST | /v1/canvas/social/vip | Online | — |
| GET | /v1/canvas/social/vip | Online | — |
| POST | /v1/canvas/tools/apistats | Online | — |
| GET | /v1/canvas/tools/apistats | Online | — |
| POST | /v1/canvas/tools/botinfo | Online | — |
| GET | /v1/canvas/tools/botinfo | Online | — |
| POST | /v1/canvas/tools/ping | Online | — |
| GET | /v1/canvas/tools/ping | Online | — |
| POST | /v1/canvas/tools/servidor | Online | — |
| GET | /v1/canvas/tools/servidor | Online | — |
| POST | /v1/canvas/tools/status | Online | — |
| GET | /v1/canvas/tools/status | Online | — |
| POST | /v1/canvas/tools/topcmds | Online | — |
| GET | /v1/canvas/tools/topcmds | Online | — |
| POST | /v1/canvas/totalcmds | Online | — |
| GET | /v1/canvas/totalcmds | Online | — |
| GET | /v1/figurinhas/:termo | Online | termo*, qtd, quantidade, count, limit |
| GET | /v1/figurinhas/aleatoria | Online | qtd, quantidade, count |
| GET | /v1/figurinhas/anime | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/attp | Online | q*, texto, text, tipo, type |
| GET | /v1/figurinhas/brat | Online | text*, texto, animado, animated |
| POST | /v1/figurinhas/brat | Online | text*, texto, animado, animated |
| GET | /v1/figurinhas/emoji | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/engracada | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/esporte | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/futebol | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/gato | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/jogo | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/meme | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/random | Online | termo*, q, query, tag, qtd, quantidade, count, limit |
| GET | /v1/figurinhas/reacao | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/romantico | Online | qtd, quantidade, count, limit |
| GET | /v1/figurinhas/status | Online | — |
| GET | /v1/figurinhas/texto | Online | q*, texto, text |
| POST | /v1/figurinhas/to-gif | Online | file* |
| POST | /v1/figurinhas/to-webp | Online | file* |
| GET | /v1/logo/1917 | Online | q*, texto, text |
| GET | /v1/logo/3druby | Online | q*, texto, text |
| GET | /v1/logo/advancedglow | Online | q*, texto, text |
| GET | /v1/logo/amongus | Online | q*, texto, text |
| GET | /v1/logo/amongus2 | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/aniversario | Online | q*, texto, text |
| GET | /v1/logo/avengers | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/blackpink2 | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/blackpinklogo | Online | q*, texto, text |
| GET | /v1/logo/blood | Online | q*, texto, text |
| GET | /v1/logo/buoys | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/captainamerica | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/cartoon | Online | q*, texto, text |
| GET | /v1/logo/cemetery | Online | q*, texto, text |
| GET | /v1/logo/clouds | Online | q*, texto, text |
| GET | /v1/logo/colorido | Online | q*, texto, text |
| GET | /v1/logo/darkgreen | Online | q*, texto, text |
| GET | /v1/logo/deadpool | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/deleting | Online | q*, texto, text |
| GET | /v1/logo/desfoque | Online | q*, texto, text |
| GET | /v1/logo/dragonball | Online | q*, texto, text |
| GET | /v1/logo/effectclouds | Online | q*, texto, text |
| GET | /v1/logo/estrelas | Online | q*, texto, text |
| GET | /v1/logo/flag | Online | q*, texto, text |
| GET | /v1/logo/flag3d | Online | q*, texto, text |
| GET | /v1/logo/freecreate | Online | q*, texto, text |
| GET | /v1/logo/frozen | Online | q*, texto, text |
| GET | /v1/logo/galaxy | Online | q*, texto, text |
| GET | /v1/logo/galaxywallpaper | Online | q*, texto, text |
| GET | /v1/logo/glitch | Online | q*, texto, text |
| GET | /v1/logo/glowing | Online | q*, texto, text |
| GET | /v1/logo/gradient | Online | q*, texto, text |
| GET | /v1/logo/graffiti | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/grafite | Online | q*, texto, text |
| GET | /v1/logo/grafite2 | Online | q*, texto, text |
| GET | /v1/logo/halloween | Online | q*, texto, text |
| GET | /v1/logo/horror | Online | q*, texto, text |
| GET | /v1/logo/joker | Online | q*, texto, text |
| GET | /v1/logo/lattering | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/ligatures | Online | q*, texto, text |
| GET | /v1/logo/lighteffects | Online | q*, texto, text |
| GET | /v1/logo/logomaker | Online | q*, texto, text |
| GET | /v1/logo/luxurygold | Online | q*, texto, text |
| GET | /v1/logo/makingneon | Online | q*, texto, text |
| GET | /v1/logo/metal3d | Online | q*, texto, text |
| GET | /v1/logo/multicoloredneon | Online | q*, texto, text |
| GET | /v1/logo/naruto | Online | q*, texto, text |
| GET | /v1/logo/neon | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/neondevil | Online | q*, texto, text |
| GET | /v1/logo/neonglitch | Online | q*, texto, text |
| GET | /v1/logo/papercut | Online | q*, texto, text |
| GET | /v1/logo/pixelglitch | Online | q*, texto, text |
| GET | /v1/logo/pornhub | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/royal | Online | q*, texto, text |
| GET | /v1/logo/sandsummer | Online | q*, texto, text |
| GET | /v1/logo/space3d | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/status | Online | — |
| GET | /v1/logo/steel | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/stone3d | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/summerbeach | Online | q*, texto, text |
| GET | /v1/logo/sunset | Online | q*, texto, text |
| GET | /v1/logo/thor | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/typography | Online | q*, texto, text |
| GET | /v1/logo/underwater | Online | q*, texto, text |
| GET | /v1/logo/vintage | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/watercolor | Online | q*, texto, text |
| GET | /v1/logo/wolf | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/wood | Online | texto1*, text1, q1, texto2, text2, q2 |
| GET | /v1/logo/wooden3d | Online | q*, texto, text |
| GET | /v1/logo/write | Online | q*, texto, text |
| GET | /v1/logo/zombie | Online | q*, texto, text |

## Consultas (38)

Consultas de fontes públicas e autorizadas, como CEP, CNPJ, bancos, FIPE e dados públicos.

| Método | Endpoint | Estado | Parâmetros |
| --- | --- | --- | --- |
| GET | /v1/consultas | Online | — |
| GET | /v1/consultas/anuncios | Online | placa* |
| GET | /v1/consultas/anuncios/preco | Online | modelo*, ano |
| GET | /v1/consultas/avaliacao | Online | fipe, ano, tipo, modelo |
| GET | /v1/consultas/banco | Online | codigo* |
| GET | /v1/consultas/cep | Online | cep* |
| GET | /v1/consultas/cidade | Online | codigo* |
| GET | /v1/consultas/cnpj | Online | cnpj* |
| GET | /v1/consultas/corretora | Online | cnpj* |
| GET | /v1/consultas/cpf | Online | cpf* |
| GET | /v1/consultas/cvm | Online | — |
| GET | /v1/consultas/ddd | Online | ddd* |
| GET | /v1/consultas/educacao | Online | tipo, identificador, escola |
| GET | /v1/consultas/feriado-mundial | Online | country, year |
| GET | /v1/consultas/feriados | Online | ano |
| GET | /v1/consultas/fipe | Online | — |
| GET | /v1/consultas/fipe/historico | Online | fipe*, ano*, tipo |
| GET | /v1/consultas/fipe/preco | Online | codigo* |
| GET | /v1/consultas/fipe/variacoes | Online | fipe*, ano*, tipo |
| GET | /v1/consultas/isbn | Online | isbn* |
| GET | /v1/consultas/leilao/busca | Online | termo* |
| GET | /v1/consultas/leilao/lote | Online | url*, termo |
| GET | /v1/consultas/ncm | Online | codigo* |
| GET | /v1/consultas/pais | Online | q* |
| GET | /v1/consultas/perfil_consumo | Online | cpf* |
| GET | /v1/consultas/placa | Online | placa*, plate |
| GET | /v1/consultas/placa/comparar | Online | placa*, plate |
| GET | /v1/consultas/placa/completa | Online | placa* |
| GET | /v1/consultas/placa2 | Online | placa*, plate |
| GET | /v1/consultas/procedencia | Online | placa* |
| GET | /v1/consultas/quilometragem | Online | placa* |
| GET | /v1/consultas/recall | Online | placa* |
| GET | /v1/consultas/sinistro | Online | placa* |
| GET | /v1/consultas/taxas | Online | — |
| GET | /v1/consultas/uf | Online | uf* |
| GET | /v1/consultas/universidades | Online | country, name, limit |
| GET | /v1/consultas/veiculo/alertas | Online | placa* |
| GET | /v1/consultas/vin | Online | chassi* |

## Buscas & Pesquisa (114)

Pesquisa na web, imagens, repositórios, notícias, clima e cotações.

| Método | Endpoint | Estado | Parâmetros |
| --- | --- | --- | --- |
| GET | /v1/bolsa/acao | Online | ticker* |
| GET | /v1/bolsa/cripto | Online | limit, per_page, currency, vs_currency |
| GET | /v1/bolsa/moeda | Online | from, to, amount |
| GET | /v1/bolsa/status | Online | — |
| GET | /v1/noticias/busca | Online | q*, query, tema, busca |
| GET | /v1/noticias/cnn | Online | — |
| GET | /v1/noticias/google | Online | language, lang, country |
| GET | /v1/noticias/nasa | Online | date, data |
| GET | /v1/noticias/status | Online | — |
| GET | /v1/scrapper/amazon | Online | q*, query, search |
| GET | /v1/scrapper/appstore | Online | q*, query, term, url, country, pais, limit, limite |
| POST | /v1/scrapper/appstore | Online | q*, query, term, url, country, pais, limit, limite |
| GET | /v1/scrapper/bing | Online | query*, q, termo, text, limit, max, quantidade |
| POST | /v1/scrapper/bing | Online | query*, q, termo, text, limit, max, quantidade |
| GET | /v1/scrapper/bing-image | Online | query*, q, termo, text, limit, max, quantidade |
| POST | /v1/scrapper/bing-image | Online | query*, q, termo, text, limit, max, quantidade |
| GET | /v1/scrapper/bing-images | Online | query*, q, termo, text, limit, max, quantidade |
| POST | /v1/scrapper/bing-images | Online | query*, q, termo, text, limit, max, quantidade |
| GET | /v1/scrapper/bsmap/models | Online | q, search, query, category, categoria, page, pagina, limit, limite, url, source_url, downloadable |
| POST | /v1/scrapper/bsmap/models | Online | q, search, query, category, categoria, page, pagina, limit, limite, url, source_url, downloadable |
| GET | /v1/scrapper/capcut | Online | url*, link |
| POST | /v1/scrapper/capcut | Online | url*, link |
| GET | /v1/scrapper/capcut-downloader | Online | url*, link |
| POST | /v1/scrapper/capcut-downloader | Online | url*, link |
| GET | /v1/scrapper/discord-nitro | Online | amount, quantidade, count, qtd, type, tipo |
| POST | /v1/scrapper/discord-nitro | Online | amount, quantidade, count, qtd, type, tipo |
| GET | /v1/scrapper/facebook | Online | url*, link |
| POST | /v1/scrapper/facebook | Online | url*, link |
| GET | /v1/scrapper/fake-discord | Online | username, name, user, message, text, mensagem, color, roleColor, bot, timestamp, hora, avatar, avatarUrl |
| POST | /v1/scrapper/fake-discord | Online | username, name, user, message, text, mensagem, color, roleColor, bot, timestamp, hora, avatar, avatarUrl |
| GET | /v1/scrapper/fake-pix | Online | valor, amount, nome, recebedor, receiver, pagador, sender, banco, bank, bancoPagador, senderBank, chave, pixKey, key, descricao, description, mensagem, data, date |
| POST | /v1/scrapper/fake-pix | Online | valor, amount, nome, recebedor, receiver, pagador, sender, banco, bank, bancoPagador, senderBank, chave, pixKey, key, descricao, description, mensagem, data, date |
| GET | /v1/scrapper/fakediscord | Online | username, name, user, message, text, mensagem, color, roleColor, bot, timestamp, hora, avatar, avatarUrl |
| POST | /v1/scrapper/fakediscord | Online | username, name, user, message, text, mensagem, color, roleColor, bot, timestamp, hora, avatar, avatarUrl |
| GET | /v1/scrapper/fakepix | Online | valor, amount, nome, recebedor, receiver, pagador, sender, banco, bank, bancoPagador, senderBank, chave, pixKey, key, descricao, description, mensagem, data, date |
| POST | /v1/scrapper/fakepix | Online | valor, amount, nome, recebedor, receiver, pagador, sender, banco, bank, bancoPagador, senderBank, chave, pixKey, key, descricao, description, mensagem, data, date |
| GET | /v1/scrapper/gift-gamepass | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-gamepass | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-gen | Online | type, tipo, plataforma, service, valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-gen | Online | type, tipo, plataforma, service, valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-netflix | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-netflix | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-playstation | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-playstation | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-playstore | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-playstore | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-psn | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-psn | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-roblox | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-roblox | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-spotify | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-spotify | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-steam | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-steam | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-xbox | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-xbox | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/gift-xcloud | Online | valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/gift-xcloud | Online | valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/giftcard | Online | type, tipo, plataforma, service, valor, value, preco, amount, quantidade, count, qtd |
| POST | /v1/scrapper/giftcard | Online | type, tipo, plataforma, service, valor, value, preco, amount, quantidade, count, qtd |
| GET | /v1/scrapper/github | Online | q*, user, username |
| GET | /v1/scrapper/githubsearch | Online | q*, query, search |
| GET | /v1/scrapper/images | Online | q*, query, search, limit, source |
| GET | /v1/scrapper/instagram/info | Online | — |
| POST | /v1/scrapper/instagram/info | Online | — |
| GET | /v1/scrapper/kwai | Online | url*, link |
| POST | /v1/scrapper/kwai | Online | url*, link |
| GET | /v1/scrapper/nitro | Online | amount, quantidade, count, qtd, type, tipo |
| POST | /v1/scrapper/nitro | Online | amount, quantidade, count, qtd, type, tipo |
| GET | /v1/scrapper/nitro-gen | Online | amount, quantidade, count, qtd, type, tipo |
| POST | /v1/scrapper/nitro-gen | Online | amount, quantidade, count, qtd, type, tipo |
| GET | /v1/scrapper/osint | Online | q*, query, alvo, username, user, name, company, cnpj, image_url, url, link, image_base64, base64 |
| POST | /v1/scrapper/osint | Online | q*, query, alvo, username, user, name, company, cnpj, image_url, url, link, image_base64, base64 |
| GET | /v1/scrapper/promo | Online | — |
| GET | /v1/scrapper/reddit | Online | q*, subreddit, community |
| GET | /v1/scrapper/roblox | Online | q*, username, user, query |
| POST | /v1/scrapper/roblox | Online | q*, username, user, query |
| GET | /v1/scrapper/roblox-grid/:gridId | Online | gridId* |
| GET | /v1/scrapper/roblox-top-players | Online | limit, limite, qtd, count |
| POST | /v1/scrapper/roblox-top-players | Online | limit, limite, qtd, count |
| GET | /v1/scrapper/soundcloud | Online | url*, link |
| POST | /v1/scrapper/soundcloud | Online | url*, link |
| GET | /v1/scrapper/SpamNGL | Online | username*, user, usuario, alvo, message*, msg, mensagem, text, texto, amount, qtd, quantidade, count, limit |
| POST | /v1/scrapper/SpamNGL | Online | username*, user, usuario, alvo, message*, msg, mensagem, text, texto, amount, qtd, quantidade, count, limit |
| GET | /v1/scrapper/spotify | Online | q*, query, search, nome |
| GET | /v1/scrapper/spotify/playlist | Online | — |
| POST | /v1/scrapper/spotify/playlist | Online | — |
| GET | /v1/scrapper/status | Online | — |
| GET | /v1/scrapper/steam | Online | — |
| GET | /v1/scrapper/stickerly | Online | url*, link, code, id |
| POST | /v1/scrapper/stickerly | Online | url*, link, code, id |
| GET | /v1/scrapper/stickerly-downloader | Online | url*, link, code, id |
| POST | /v1/scrapper/stickerly-downloader | Online | url*, link, code, id |
| GET | /v1/scrapper/stickerly-search | Online | query*, q, termo, text, limit, max, quantidade |
| POST | /v1/scrapper/stickerly-search | Online | query*, q, termo, text, limit, max, quantidade |
| GET | /v1/scrapper/strava | Online | id*, url, link, athlete, user, q, query, details, limit, cookie, debug |
| POST | /v1/scrapper/strava | Online | id*, url, link, athlete, user, q, query, details, limit, cookie, debug |
| GET | /v1/scrapper/threads | Online | url*, link |
| POST | /v1/scrapper/threads | Online | url*, link |
| GET | /v1/scrapper/trend | Online | — |
| GET | /v1/scrapper/trends | Online | — |
| GET | /v1/scrapper/twitter-stalk | Online | username*, user, usuario, q |
| POST | /v1/scrapper/twitter-stalk | Online | username*, user, usuario, q |
| GET | /v1/scrapper/twitterstalk | Online | username*, user, usuario, q |
| POST | /v1/scrapper/twitterstalk | Online | username*, user, usuario, q |
| GET | /v1/scrapper/whatsapp-groups | Online | query*, q, tema, name |
| POST | /v1/scrapper/whatsapp-groups | Online | query*, q, tema, name |
| GET | /v1/scrapper/wiki | Online | q*, query, search |
| GET | /v1/scrapper/wikipedia | Online | q*, query, search |
| GET | /v1/scrapper/zipgit | Online | url*, repo, q |
| GET | /v1/weather | Online | city, cidade, q, local |
| GET | /v1/weather/current | Online | city, cidade, q, local |
| GET | /v1/weather/forecast | Online | city, cidade, q, local |
| GET | /v1/weather/status | Online | — |

## Games & Perfis (115)

Informações públicas e funcionalidades relacionadas a jogos, esportes e entretenimento.

| Método | Endpoint | Estado | Parâmetros |
| --- | --- | --- | --- |
| GET | /v1/entretenimento/anime | Online | q*, limit |
| GET | /v1/entretenimento/filme | Online | q*, query, title, filme |
| GET | /v1/entretenimento/filme/streaming | Online | q*, query, title, filme, country |
| GET | /v1/entretenimento/frases | Online | tipo |
| GET | /v1/entretenimento/letra | Online | q*, artist |
| GET | /v1/entretenimento/livros | Online | q*, limit |
| GET | /v1/entretenimento/manga | Online | q*, limit |
| GET | /v1/entretenimento/receita | Online | q* |
| GET | /v1/entretenimento/rickandmorty | Online | type, q, page |
| GET | /v1/entretenimento/serie | Online | q*, query, title, serie |
| GET | /v1/entretenimento/status | Online | — |
| GET | /v1/esporte/espn/placar | Online | — |
| GET | /v1/esporte/futebol/artilheiros | Online | liga, league, code |
| GET | /v1/esporte/futebol/jogos | Online | — |
| GET | /v1/esporte/futebol/noticias | Online | — |
| GET | /v1/esporte/futebol/tabela | Online | liga, league, code |
| GET | /v1/esporte/nba | Online | — |
| GET | /v1/esporte/status | Online | — |
| GET | /v1/games/chess/perfil | Online | user* |
| GET | /v1/games/dnd | Online | resource, slug |
| GET | /v1/games/ff/addlike | Online | id* |
| GET | /v1/games/ff/addlike2 | Online | id* |
| GET | /v1/games/ff/bots | Online | — |
| GET | /v1/games/ff/change-avatar | Online | NewAvatar*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/change-character | Online | NewCharacterId*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/change-outfit | Online | slot*, NewId*, CharId, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/check-guest | Online | id* |
| POST | /v1/games/ff/check-guest | Online | accounts*, proxy |
| GET | /v1/games/ff/clan | Online | uid*, region*, formatar |
| GET | /v1/games/ff/clan-join | Online | clan*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/clan-quit | Online | clan*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/clothes/:file | Online | file* |
| GET | /v1/games/ff/codiguin | Online | — |
| GET | /v1/games/ff/dynamic-duo | Online | access_token, jwt_token, uid, password, formatar |
| GET | /v1/games/ff/equip-backpack | Online | Id*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/equip-emote | Online | NewEmote*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/equip-weapon-skin | Online | NewWeapon*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/friend-accept | Online | id*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/friend-add | Online | id*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/friend-reject | Online | id*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/friend-remove | Online | id*, access_token, jwt_token, uid, password |
| GET | /v1/games/ff/friends | Online | access_token, jwt_token, uid, password |
| GET | /v1/games/ff/gerarnick | Online | nome* |
| GET | /v1/games/ff/get-one-db | Online | uid*, format |
| GET | /v1/games/ff/get-two-db | Online | uid*, format |
| GET | /v1/games/ff/guest | Online | uid*, password* |
| GET | /v1/games/ff/history-login | Online | access_token, jwt_token, uid, password, formatar |
| GET | /v1/games/ff/history-passe | Online | uid*, region* |
| GET | /v1/games/ff/info | Online | id* |
| GET | /v1/games/ff/info-item | Online | id* |
| GET | /v1/games/ff/inventory | Online | access_token, jwt_token, uid, password, images |
| GET | /v1/games/ff/items/:file | Online | file* |
| GET | /v1/games/ff/me | Online | formatar |
| GET | /v1/games/ff/outfit | Online | access_token, jwt_token, uid, password, images |
| GET | /v1/games/ff/perfil | Online | id* |
| GET | /v1/games/ff/player | Online | uid*, region*, images, formatar, forceRefresh |
| GET | /v1/games/ff/profile-card/:file | Online | file* |
| GET | /v1/games/ff/result | Online | id*, type*, format |
| GET | /v1/games/ff/revoke-token | Online | access_token*, formatar |
| GET | /v1/games/ff/search-clan | Online | query*, region*, formatar |
| GET | /v1/games/ff/search-player | Online | query*, region*, formatar |
| GET | /v1/games/ff/stalk | Online | id* |
| GET | /v1/games/ff/suspect | Online | access_token, jwt_token, uid, password, time |
| GET | /v1/games/ff/token | Online | access_token, uid, password, jwt_token, eat, formatar |
| GET | /v1/games/ff/wallet | Online | access_token, jwt_token, uid, password, formatar |
| GET | /v1/games/free-to-play | Online | platform, category, limit |
| GET | /v1/games/gratis | Online | — |
| GET | /v1/games/mc-server | Online | host*, type |
| GET | /v1/games/mc-skin | Online | username* |
| GET | /v1/games/mcpedl/apk-direto | Online | slug |
| GET | /v1/games/mcpedl/baixar | Online | slug* |
| GET | /v1/games/mcpedl/buscar | Online | q*, page, limit |
| GET | /v1/games/mcpedl/categoria | Online | slug*, page, limit |
| GET | /v1/games/mcpedl/categorias | Online | — |
| GET | /v1/games/mcpedl/cotm | Online | limit |
| GET | /v1/games/mcpedl/detalhes | Online | slug* |
| GET | /v1/games/mcpedl/estatisticas | Online | — |
| GET | /v1/games/mcpedl/guias | Online | os |
| GET | /v1/games/mcpedl/item-video | Online | slug* |
| GET | /v1/games/mcpedl/link-direto | Online | url, slug |
| GET | /v1/games/mcpedl/maps | Online | page, limit |
| GET | /v1/games/mcpedl/mods | Online | page, limit |
| GET | /v1/games/mcpedl/novos | Online | reset |
| GET | /v1/games/mcpedl/resolver-video | Online | url* |
| GET | /v1/games/mcpedl/scripts | Online | sub, page, limit |
| GET | /v1/games/mcpedl/servers | Online | page, limit |
| GET | /v1/games/mcpedl/shaders | Online | page, limit |
| GET | /v1/games/mcpedl/sitemap | Online | limit |
| GET | /v1/games/mcpedl/skins | Online | sub, page, limit |
| GET | /v1/games/mcpedl/slugs | Online | limit |
| GET | /v1/games/mcpedl/subcategorias | Online | categoria |
| GET | /v1/games/mcpedl/texture-packs | Online | page, limit |
| GET | /v1/games/mcpedl/varredura | Online | limit |
| GET | /v1/games/mcpedl/versoes | Online | limit |
| GET | /v1/games/mcpedl/video | Online | url* |
| GET | /v1/games/minecraft/server | Online | ip*, edition |
| GET | /v1/games/minecraft/skin | Online | nick* |
| GET | /v1/games/modrinth/buscar | Online | q, type, limit |
| GET | /v1/games/ofertas | Online | q, limit |
| GET | /v1/games/pokemon | Online | q*, name, pokemon, id |
| GET | /v1/games/steam/busca | Online | q*, limit |
| GET | /v1/games/steam/promocoes | Online | limit, max_price, sort |
| GET | /v1/games/trivia | Online | amount, difficulty, type |
| GET | /v1/games/valorant/agentes | Online | q |
| GET | /v1/games/valorant/armas | Online | q |
| GET | /v1/games/yu-gi-oh | Online | q*, limit |
| GET | /v1/religioso/biblia | Online | q*, query, passagem |
| GET | /v1/religioso/capitulo | Online | — |
| GET | /v1/religioso/harpa | Online | q*, hino, busca |
| GET | /v1/religioso/missa | Online | dia, mes |
| GET | /v1/religioso/oracao | Online | q*, oracao, nome |
| GET | /v1/religioso/promessa | Online | — |
| GET | /v1/religioso/santo | Online | — |
| GET | /v1/religioso/status | Online | — |
| GET | /v1/religioso/terco | Online | — |

## Ferramentas (101)

QR Code, Base64, Hash, AES, JWT, validações, geradores e utilidades.

| Método | Endpoint | Estado | Parâmetros |
| --- | --- | --- | --- |
| GET | /v1/bsmap/models | Online | q, search, query, category, categoria, page, pagina, limit, limite, url, source_url, downloadable |
| POST | /v1/bsmap/models | Online | q, search, query, category, categoria, page, pagina, limit, limite, url, source_url, downloadable |
| GET | /v1/bsmap/preview | Online | name, title, id |
| GET | /v1/download/favicon-hd | Online | url*, size |
| GET | /v1/download/metadata | Online | url* |
| GET | /v1/download/soundcloud | Online | url* |
| GET | /v1/download/spotify/capa | Online | url* |
| POST | /v1/download/sticker-pack | Online | file*, fit, quality |
| GET | /v1/download/sticker-pack | Online | file*, fit, quality |
| GET | /v1/download/thumbnail | Online | url* |
| GET | /v1/emojimix | Online | — |
| POST | /v1/emojimix | Online | — |
| GET | /v1/media/temp/:mediaId | Online | mediaId* |
| GET | /v1/osint | Online | q*, query, alvo, username, user, name, company, cnpj, image_url, url, link, image_base64, base64 |
| POST | /v1/osint | Online | q*, query, alvo, username, user, name, company, cnpj, image_url, url, link, image_base64, base64 |
| GET | /v1/remover-fundo | Online | — |
| POST | /v1/remover-fundo | Online | — |
| GET | /v1/social/bio/formatar | Online | text* |
| GET | /v1/social/bluesky/perfil | Online | handle*, limit |
| GET | /v1/social/github/card | Online | user* |
| GET | /v1/social/hashtag/gerador | Online | q*, lang |
| GET | /v1/social/oembed | Online | url* |
| GET | /v1/social/reddit/post | Online | subreddit, url, limit |
| GET | /v1/social/whatsapp/link | Online | phone*, text |
| GET | /v1/spotify/playlist | Online | url*, limit, covers, resolve |
| POST | /v1/spotify/playlist | Online | url*, limit, covers, resolve |
| GET | /v1/srapper/strava | Online | id*, url, link, athlete, user, q, query, details, limit, cookie, debug |
| POST | /v1/srapper/strava | Online | id*, url, link, athlete, user, q, query, details, limit, cookie, debug |
| GET | /v1/sticker/emojimix | Online | emoji1*, emoji2*, format |
| POST | /v1/sticker/emojimix | Online | emoji1*, emoji2*, format |
| GET | /v1/tools/aes | Online | texto*, text |
| POST | /v1/tools/audiotxt | Online | audio* |
| GET | /v1/tools/barcode | Online | text* |
| GET | /v1/tools/base32 | Online | texto*, text, q |
| GET | /v1/tools/base64 | Online | texto*, text, q |
| GET | /v1/tools/check-ban | Online | phone*, numero, number, telefone, ddi, countryCode, origin |
| POST | /v1/tools/check-ban | Online | phone*, numero, number, telefone, ddi, countryCode, origin |
| GET | /v1/tools/checkban | Online | phone*, numero, number, telefone, ddi, countryCode, origin |
| POST | /v1/tools/checkban | Online | phone*, numero, number, telefone, ddi, countryCode, origin |
| GET | /v1/tools/chmod | Online | mode* |
| GET | /v1/tools/cifra-cesar | Online | texto*, text, deslocamento, shift |
| GET | /v1/tools/clt | Online | salario*, dependentes, tipo |
| GET | /v1/tools/cnpj-gerar | Online | qtd |
| GET | /v1/tools/color | Online | hex* |
| GET | /v1/tools/cpf-gerar | Online | qtd |
| GET | /v1/tools/cron | Online | expr*, count |
| POST | /v1/tools/csv-to-json | Online | csv*, delimiter |
| GET | /v1/tools/dicionario | Online | word*, lang |
| POST | /v1/tools/diff | Online | text1*, text2* |
| GET | /v1/tools/dns | Online | domain*, type |
| GET | /v1/tools/email-check | Online | email* |
| GET | /v1/tools/encoder | Online | texto*, text, q |
| GET | /v1/tools/fuso | Online | tz |
| GET | /v1/tools/gradient | Online | cor1, color1, cor2, color2 |
| GET | /v1/tools/hash | Online | texto*, text, q |
| GET | /v1/tools/headers | Online | url* |
| POST | /v1/tools/html-to-md | Online | html* |
| POST | /v1/tools/imagem/circle | Online | file*, size |
| POST | /v1/tools/imagem/collage | Online | images*, size |
| POST | /v1/tools/imagem/compress | Online | file*, quality, format |
| POST | /v1/tools/imagem/converter | Online | file*, format, quality |
| POST | /v1/tools/imagem/crop | Online | file*, x, y, width*, height* |
| POST | /v1/tools/imagem/effects | Online | file*, effect* |
| POST | /v1/tools/imagem/metadata | Online | file* |
| POST | /v1/tools/imagem/paleta | Online | file*, colors |
| POST | /v1/tools/imagem/resize | Online | file*, width, height, fit |
| POST | /v1/tools/imagem/watermark | Online | file*, text, opacity, position |
| GET | /v1/tools/imc | Online | peso*, altura* |
| GET | /v1/tools/ip | Online | ip |
| POST | /v1/tools/json-to-csv | Online | data*, delimiter |
| GET | /v1/tools/juros | Online | capital*, taxa*, meses, tipo |
| GET | /v1/tools/jwt-decode | Online | token* |
| GET | /v1/tools/jwt-sign | Online | payload*, secret*, expires_in |
| POST | /v1/tools/jwt-sign | Online | payload*, secret*, expires_in |
| POST | /v1/tools/md-to-html | Online | markdown* |
| GET | /v1/tools/meta | Online | url* |
| GET | /v1/tools/npm | Online | pkg* |
| GET | /v1/tools/password | Online | len, length |
| GET | /v1/tools/pix-decode | Online | brcode*, pix |
| GET | /v1/tools/pix-gerar | Online | chave*, nome, cidade, valor, txid |
| GET | /v1/tools/pypi | Online | pkg* |
| GET | /v1/tools/qrcode | Online | text*, texto, q, data, size |
| POST | /v1/tools/regex | Online | pattern*, flags, text* |
| GET | /v1/tools/regex | Online | pattern*, flags, text* |
| GET | /v1/tools/remover-fundo | Online | url, image_file, format |
| POST | /v1/tools/remover-fundo | Online | url, image_file, format |
| GET | /v1/tools/robots | Online | domain* |
| GET | /v1/tools/shorten | Online | url*, link, q, provider, service |
| GET | /v1/tools/ssl | Online | domain*, port |
| GET | /v1/tools/status | Online | — |
| GET | /v1/tools/texto | Online | action*, text |
| GET | /v1/tools/timestamp | Online | value, tz |
| GET | /v1/tools/totp | Online | secret*, period, digits |
| GET | /v1/tools/unidades | Online | value*, from*, to* |
| GET | /v1/tools/unshorten | Online | url* |
| GET | /v1/tools/user-agent | Online | ua |
| GET | /v1/tools/uuid | Online | version, count |
| GET | /v1/tools/valida-cartao | Online | numero* |
| GET | /v1/tools/valida-cnpj | Online | cnpj* |
| GET | /v1/tools/valida-cpf | Online | cpf* |
| GET | /v1/tools/valida-doc | Online | tipo*, valor* |

## Internet & Developer Tools (3)

WHOIS, status HTTP, cálculo CIDR, inspeção técnica e ferramentas para desenvolvedores.

| Método | Endpoint | Estado | Parâmetros |
| --- | --- | --- | --- |
| GET | /v1/tools/cidr | Online | cidr* |
| GET | /v1/tools/http-status | Online | codigo*, code |
| GET | /v1/tools/whois | Online | domain*, q, url |
