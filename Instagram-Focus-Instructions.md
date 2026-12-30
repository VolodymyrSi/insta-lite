# Інструкція для агента — Instagram Focus

## 1. Завдання

Виконати реверс-інжиніринг наданого Android-застосунку Instagram та створити модифікований клієнт, який зберігає оригінальний дизайн і соціальний функціонал, але прибирає механіки нескінченного споживання контенту, алгоритмічні рекомендації та рекламу.

Використовувати оригінальний нативний клієнт. Зберегти його зовнішній вигляд, продуктивність і звичну поведінку.

## 2. Інструменти

- **JADX** — декомпіляція та аналіз Java/Kotlin-коду.
- **APKTool** — розпакування APK та аналіз ресурсів.
- **REA (Reverse Engineer Anything)** — дослідження структури застосунку.
- **Smali / Baksmali** — аналіз і модифікація байткоду.
- **dexlib2** — програмна модифікація DEX-файлів.
- **APKEditor** — об'єднання split APK.
- **Android SDK Build Tools** — dexdump, aapt2, zipalign, apksigner.
- **ADB та Android Emulator** — встановлення й тестування.
- **Python** — автоматизація аналізу та патчів.

## 3. Reels

У внутрішній архітектурі Instagram короткі відео переважно називаються `Clips`.

Необхідно знайти всі точки входу в Reels і змінити їхню поведінку відповідно до таблиці.

| Точка контакту | Необхідна поведінка |
|---|---|
| Нижня панель навігації | 🔴 Прибрати кнопку Reels |
| Горизонтальний свайп із головної | 🔴 Вимкнути перехід у Reels |
| Запуск застосунку відразу на Reels | 🔴 Вимкнути |
| Рекомендовані Reels у стрічці | 🔴 Прибрати |
| Горизонтальні добірки Reels | 🔴 Прибрати |
| Reels від підписок | 🟢 Залишити як звичайні відеопости |
| Explore | 🔴 Прибрати сітку рекомендацій |
| Результати пошуку | 🔴 Прибрати рекомендовані Reels |
| Вкладка Reels у профілях | 🔴 Прибрати |
| Reels у загальній сітці профілю | 🟢 Залишити без нескінченного гортання |
| Reels у репостах | 🟢 Залишити перегляд конкретного відео |
| Reels у Stories | 🟢 Залишити перегляд конкретного відео |
| Reels у Direct | 🟢 Залишити без нескінченного гортання |
| Blend | 🔴 Прибрати |
| Friends — відео, які лайкнули друзі | 🔴 Прибрати |
| Збережені Reels | 🟢 Залишити |
| Вподобані Reels | 🟢 Залишити |
| Зовнішні посилання | 🟢 Відкривати лише конкретне відео |
| Рекомендаційні push-сповіщення | 🔴 Прибрати |
| Створення власних Reels | 🟢 Залишити |
| Автоматичне відтворення | 🔴 Вимкнути |
| Автоматичний перехід до наступного відео | 🔴 Вимкнути |

### Ключові компоненти для аналізу

```text
ClipsViewerSource
ClipsViewerConfig
ClipsViewerLauncher
ClipsTabFragment
ClipsVideoPlayer
SwipeableTabsPagerBinder
AutoplayManager
AutoplayManagerFactory
CLIPS_CHAINING_OFF
```

### Ідентифікатори інтерфейсу

```text
clips_tab
fragment_clips
profile_clips
clips_viewer_container
clips_viewer_fragment_container
clips_viewer_view_pager
clips_tab_view_pager
clips_tab_grid_recyclerview
clips_netego_controller
swipeable_tab_view_pager
```

Особливу увагу приділити `ClipsViewerSource`. У версії Instagram 460.0.0.45.74 знайдено 231 контекст відкриття плеєра.

### Основна логіка

Якщо користувач відкриває конкретний Reel через Direct, Stories, профіль або зовнішнє посилання, він повинен мати можливість:

- Переглянути відео.
- Поставити лайк.
- Прокоментувати.
- Зберегти.
- Переслати.
- Повернутися на попередній екран.

Гортання до наступного рекомендованого відео має бути недоступним.

## 4. Головна стрічка

За замовчуванням застосунок повинен відкривати режим **Following / Підписки**.

| Елемент | Необхідна поведінка |
|---|---|
| Публікації підписок | 🟢 Залишити |
| Фото та каруселі | 🟢 Залишити |
| Відеопублікації підписок | 🟢 Залишити |
| Stories підписок | 🟢 Залишити |
| Suggested for you | 🔴 Прибрати |
| Suggested accounts | 🔴 Прибрати |
| Recommended posts | 🔴 Прибрати |
| Suggested Reels | 🔴 Прибрати |
| Discover people | 🔴 Прибрати |
| Threads-рекомендації | 🔴 Прибрати |
| Рекламні публікації | 🔴 Прибрати |
| Paid partnership | 🟢 Залишити |

### Ключові пошукові маркери

```text
FEED_TIMELINE_FOLLOWING
FEED_TIMELINE_FAVORITES
FEED_TIMELINE_MIXED_UNCONNECTED
FEED_TIMELINE_ALL
MainFeedDeliveryController
feed_items
recommendation_data
ClipsNetego
ThreadsInFeedUnitClientDictImpl
GIXUClientData
Ad4adDictImpl
```

### UI-компоненти

```text
feed_switcher
main_feed_feed_switcher_view_pager
suggested_users_container
suggested_users_label
suggested_entity_card_container
suggested_media_container
top_of_feed_suggested_users_row_container
discover_top_accounts_button
related_accounts_stub
```

За можливості фільтрувати небажані елементи до їх відображення, щоб у стрічці не залишалося порожніх блоків.

## 5. Explore та пошук

При відкритті вкладки пошуку користувач повинен бачити порожню сторінку з рядком пошуку.

### Прибрати

- Сітку рекомендованих фото та відео.
- Рекомендовані Reels.
- Тренди.
- Категорії інтересів.
- Рекомендації акаунтів.
- Рекламні блоки.
- Автоматичне відтворення відео.

### Залишити

- Рядок пошуку.
- Історію пошуку.
- Пошук користувачів.
- Пошук за ключовими словами.
- Хештеги та локації.
- Результати за свідомо введеним запитом.

### Компоненти для аналізу

```text
ExploreFragment
ExploreFragment.setupGrid
ExploreFragmentConfig
ExploreSearchController
ExploreActionBarViewModel
ExploreActionBar
explore_grid_fetch
explore_action_bar
explore_image_view_item
explore_projects_container
pill_bar_rv
search_tab
search_edit_text
```

## 6. Видалення реклами

Необхідно окремо дослідити кожну поверхню показу реклами. Instagram використовує різні механізми доставки рекламного контенту для стрічки, Stories, Reels та Explore.

### Рекламні формати

| Розташування | Внутрішні ідентифікатори |
|---|---|
| Головна стрічка | `FEED_ADS`, `FEED_AD` |
| Рекламні каруселі | `FEED_MULTI_ADS`, `FEED_HSCROLL_AD` |
| Персоналізовані рекламні блоки | `FEED_PAE_MULTI_ADS` |
| Stories | `STORIES_ADS`, `STORIES_AD` |
| Панель Stories | `STORIES_TRAY_ADS` |
| Рекламні добірки Stories | `STORIES_FEED_OF_ADS` |
| Explore | `EXPLORE_GRID_ADS` |
| Пошук | `SEARCH_GRID_ADS` |
| Профілі | `PROFILE_ADS` |
| Reels | `REELS_ADS` |
| Рекламні добірки Reels | `REELS_MULTI_ADS` |
| Реклама поверх відео | `REELS_OVERLAY_ADS` |
| Коментарі | `COMMENT_SHEET_FEED_OF_ADS` |
| Direct | `DIRECT_AD_FEED_OF_ADS` |

### Рекламні контролери й сервіси

Знайти відповідні реалізації за такими іменами та маркерами:

```text
MainFeedDeliveryController.initializeFeedAdsController
SponsoredContentController
ReelAdsController
StoriesAdsPrefetchController
ReelSponsoredApiUtil
ReelSponsoredApiUtil.createReelsSponsoredContentRequestTask
ClipsAdsCacheEntityConverter
AdsAndNetegoStreaming
```

### Маркери рекламних даних

```text
isSponsored
is_sponsored
is_story_sponsored
injected_reels_media
injectedReelsAds
injectedStoriesAds
getInjectedReelsAds
getInjectedStoriesAds
ad_insertion
skip_ad_insertion
AD_INSERTION
```

### Мережеві маршрути, знайдені в коді

```text
feed/injected_reels_media/
feed/injected_reels_media_www/
feed/async_ads_ranking/
ads/async_ads/
discover/feed_style_feed_of_ads/
```

Використовувати ці назви як орієнтири для пошуку відповідних обробників. Частина з них є рядками аналітики або назвами форматів, тому перед змінами перевіряти фактичне призначення компонента.

### Виняток для авторських інтеграцій

```text
isPaidPartnership
Paid partnership
```

Зберегти звичайні публікації авторів із позначкою рекламного партнерства.

## 7. Окрема увага рекламі в Stories

Фільтрації головної стрічки недостатньо для видалення реклами між історіями.

У внутрішньому коді Instagram слово `Reel` також використовується для Stories.

### Дослідити

```text
ReelAdsController
StoriesAdsPrefetchController
ReelSponsoredApiUtil
SponsoredReelViewerItemBinder
SponsoredReelSponsoredLabelFooterBinder
SponsoredReelViewerItemProgressBarBinder
SponsoredReelViewerItemDelegateImpl
AdsAndNetegoStreaming
```

### Перевірити всі механізми доставки

- Початкове завантаження реклами.
- Попереднє завантаження.
- Довантаження під час перегляду.
- Вставки між звичайними історіями.
- Кешовані рекламні матеріали.
- Відновлення попередньої черги реклами.
- Рекламні каруселі.
- Повторні рекламні переходи.

Особливу увагу приділити наступним маркерам:

```text
HEADLOAD
TAILLOAD
PREFETCH
has_inserted_item
num_ads_in_pool
has_in_pool_item
restorePreviousPool
inserted_ad_indices
cached_ads
stories_feed_of_ads
```

Кінцевий результат — безперервний перегляд звичайних Stories без рекламних вставок, чорних екранів, порожніх сторінок і зависань.

## 8. Meta AI

Прибрати точки входу до Meta AI з основного інтерфейсу.

```text
meta_ai_button
meta_ai_app_section
meta_ai_ring
meta_ai_search_btn
meta_ai_hcm_layout
meta_ai_hcm_search_plugin_container
direct_ai_agents_entry_point
ai_agents_row_container
profile_ai_search_button
row_thread_composer_meta_ai_discover
row_thread_composer_meta_ai_invocation
row_thread_composer_meta_ai_voice
```

Зберегти звичайний пошук, Direct та можливість написання повідомлень.

## 9. Threads, Blend та соціальні рекомендації

Прибрати рекламування інших продуктів Meta й додаткові рекомендаційні канали.

```text
ThreadsInFeedUnitClientDictImpl
suggested_entity_barcelona_upsell_button
reel_netego_threads_in_stories_social_context_container
reel_netego_threads_in_stories_swarm_overlay_container
row_threads_in_stories_carousel_media_container
blend_chat_entry_point
direct_share_sheet_blend_bulk_invite_button
clips_viewer_clips_blend
CLIPS_FRIEND_LANE
```

## 10. Автоматичне відтворення відео

Дослідити компоненти:

```text
AutoplayManager
AutoplayManagerFactory
AutoplayConfiguration
AutoplayGlobalConfig
AutoplayManager.maybeStartPlayingAnotherVideo
ClipsVideoPlayer.prepareVideo
autoPlayEnabled
```

Відео повинно починати відтворення після свідомої дії користувача. Зберегти можливість ручного запуску, паузи, перемотування та керування звуком.

## 11. Що заборонено ламати у процесі модифікації

- Авторизацію та двофакторну автентифікацію.
- Direct, голосові повідомлення та дзвінки.
- Завантаження фотографій і відео.
- Публікацію Stories.
- Перегляд профілів.
- Коментарі та лайки.
- Збережені публікації.
- Налаштування приватності.
- Сповіщення про особисті повідомлення.
- Перемикання між акаунтами.
- Оригінальний дизайн і локалізацію.
- Механізми безпеки застосунку.

Не додавати сторонню аналітику, додаткові дозволи, зовнішні сервери чи механізми збору даних.

## 12. Збірка та тестування

Після завершення модифікацій:

1. Зібрати всі змінені DEX-файли.
2. Об'єднати split APK в один звичайний APK.
3. Перевірити цілісність ресурсів.
4. Виконати zipalign.
5. Підписати власним ключем.
6. Зберегти ключ для наступних оновлень.
7. Перевірити встановлення на Android Emulator.
8. Перевірити холодний запуск і відсутність критичних помилок.
9. Окремо протестувати кожну функцію після авторизації за наявності тестового акаунта.
10. Надати готовий APK та звіт про реалізовані й неперевірені зміни.

## 13. Кінцевий результат

Користувач повинен отримати Instagram, у якому він може спілкуватися, переглядати контент своїх підписок, шукати людей і публікувати власні матеріали без нав'язливих рекомендацій, реклами та нескінченного гортання коротких відео.

**Головний принцип проєкту — зберегти функціональність соціальної мережі й прибрати механіки, що стимулюють неконтрольоване споживання контенту.**
