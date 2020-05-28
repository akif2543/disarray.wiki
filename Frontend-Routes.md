## Frontend Routes

The components are organized as such:

- `Root`
  - `App`
    - `Navbar`
      - `PinsDropdown`
      - `SearchBar`
      - `MentionsDropdown`
    - `ServerBar`
      - `HomeButton`
      - `ServerIcon`
    - `LeftSidebar`
      - `ChannelListItem`
      - `ConversationListItem`
      - `DiscoverCategory`
      - `UserSettingsBar`
    - (main component goes here)

The following routes, defined in `App` will render the main components:

- `/`
  - `Splash`
- `/login`
  - `SessionForm`
- `/@me`
  - `FriendsContainer`
    - `Friend`
    - `ActivityBar`
      - `ActivityItem`
- `/@me/settings`
  - `SettingsContainer`
    - `SettingsBar`
    - `Settings`
- `/@me/:conversation_id/`
  - `ConversationContainer`
    - `MessageList`
      - `Message`
    - `MemberBar`
      - `Member`
        - `MemberPopout`
          - `UserProfile`
    - `MessageForm`
- `/channels/:channel_id`
  - `ChannelContainer`
    - `MessageList`
      - `Message`
    - `MemberBar`
      - `Member`
        - `MemberPopout`
          - `UserProfile`
  - `MessageForm`
- `/servers/discover`
  - `DiscoverJumbotron`
    - `SearchBar`
  - `ServerIndex`
    - `ServerIndexItem`
- `/:server_id/settings`
  - `SettingsContainer`
    - `SettingsBar`
    - `Settings`
