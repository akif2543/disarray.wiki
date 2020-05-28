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
- `/@me/:conversation_id/`
  - `ConversationContainer`
    - `Message`
  - `MemberBar`
    - `Member`
  - `MessageForm`
- `channels/:channel_id`
  - `ChannelContainer`
    - `Message`
  - `MemberBar`
    - `Member`
      - `MemberPopout`
        - `UserProfile`
  - `MessageForm`
- `servers/discover`
  - `DiscoverJumbotron`
    - `SearchBar`
  - `ServerIndex`
    - `ServerIndexItem`
