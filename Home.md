# 프로젝트 구조

```
│
├─public
│      favicon.ico
│      index.html
│
└─src
    │  App.jsx
    │  index.js
    │
    ├─apis
    │  └─utils
    │          fetch.js
    │
    ├─assets
    │  ├─fonts
    │  │  ├─noto-sans
    │  │  │
    │  │  └─pretendard
    │  │
    │  └─images
    │      │
    │      └─icons
    │
    ├─components
    │  ├─Badges
    │  │  ├─Emoji
    │  │  │      Emoji.jsx
    │  │  │      Emoji.style.js
    │  │  │      index.js
    │  │  │
    │  │  ├─From
    │  │  │      From.jsx
    │  │  │      From.style.js
    │  │  │      index.js
    │  │  │
    │  │  └─Relationship
    │  │          index.js
    │  │          Relationship.jsx
    │  │          Relationship.style.js
    │  │
    │  ├─Button
    │  │  │  Button.jsx
    │  │  │  Button.style.js
    │  │  │  index.js
    │  │  │
    │  │  ├─ArrowButton
    │  │  │      ArrowButton.jsx
    │  │  │      ArrowButton.style.js
    │  │  │      index.js
    │  │  │
    │  │  ├─OutlinedButton
    │  │  │      index.js
    │  │  │      OutlinedButton.jsx
    │  │  │      OutlinedButton.style.js
    │  │  │
    │  │  ├─RoundAddButton
    │  │  │      index.js
    │  │  │      RoundAddButton.jsx
    │  │  │      RoundAddButton.style.js
    │  │  │
    │  │  ├─SecondaryButton
    │  │  │      index.js
    │  │  │      SecondaryButton.jsx
    │  │  │      SecondaryButton.style.js
    │  │  │
    │  │  └─ToggleButton
    │  │          index.js
    │  │          ToggleButton.jsx
    │  │          ToggleButton.style.js
    │  │
    │  ├─CardList
    │  │  │  CardList.jsx
    │  │  │  CardList.style.js
    │  │  │  index.js
    │  │  │
    │  │  └─Card
    │  │          Card.jsx
    │  │          Card.style.js
    │  │          index.js
    │  │
    │  ├─Dropdown
    │  │      Dropdown.jsx
    │  │      Dropdown.style.js
    │  │      index.js
    │  │
    │  ├─Input
    │  │      index.js
    │  │      Input.jsx
    │  │      Input.style.js
    │  │
    │  ├─Modal
    │  │      index.js
    │  │      Modal.jsx
    │  │      Modal.style.js
    │  │
    │  ├─NavBar
    │  │      index.js
    │  │      NavBar.jsx
    │  │      NavBar.style.js
    │  │
    │  ├─NavBarSub
    │  │  │  index.js
    │  │  │  NavBarSub.jsx
    │  │  │  NavBarSub.style.js
    │  │  │
    │  │  ├─EmojiList
    │  │  │      EmojiList.jsx
    │  │  │      EmojiList.style.js
    │  │  │      index.js
    │  │  │
    │  │  └─Share
    │  │          index.js
    │  │          Share.jsx
    │  │          Share.style.js
    │  │
    │  ├─PaperCard
    │  │      index.js
    │  │      PaperCard.jsx
    │  │      PaperCard.style.js
    │  │
    │  ├─TextEditor
    │  │      index.js
    │  │      TextEditor.jsx
    │  │      TextEditor.style.js
    │  │
    │  └─Toasts
    │      │  index.js
    │      │  Toasts.jsx
    │      │  Toasts.style.js
    │      │
    │      └─CopyToClipboard
    │              CopyToClipboard.jsx
    │              index.js
    │
    ├─hooks
    │      useRequest.js
    │      useToast.js
    │
    ├─pages
    │  ├─CreateMessagePage
    │  │      CreateMessagePage.jsx
    │  │      CreateMessagePage.style.js
    │  │      index.js
    │  │
    │  ├─CreatePaperPage
    │  │      CreatePaperPage.jsx
    │  │      CreatePaperPage.style.js
    │  │      index.js
    │  │
    │  ├─MainPage
    │  │      index.js
    │  │      MainPage.jsx
    │  │      MainPage.style.js
    │  │
    │  ├─MessageListPage
    │  │      index.js
    │  │      MessageListPage.jsx
    │  │      MessageListPage.style.js
    │  │
    │  └─PaperListPage
    │          index.js
    │          PaperListPage.jsx
    │          PaperListPage.style.js
    │
    ├─styles
    │      fontStyle.js
    │      GlobalStyle.js
    │      mediaQuery.js
    │      palette.js
    │      reset.js
    │      zIndexStyle.js
    │
    └─utils
            constants.js
            formatDate.js
```