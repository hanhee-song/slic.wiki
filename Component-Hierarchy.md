
#### MainPage
* Navbar
  * SessionButtonsContainer + SessionButtons
    * State: session* FrontPage
  * EmailFormContainer + EmailForm
    * State: session - email
* Footer

#### Session
* Navbar
  * SessionButtonsContainer + SessionButtons
    * State: session
* SessionFormContainer + SessionForm
  * Route: /#/get-started and /#/sign
  * State: errors.session
* Footer

#### Workspace
* SidebarContainer
  * CurrentUserContainer + CurrentUser
    * State: session - currentUser
  * ChannelIndexContainer + ChannelIndex
    * State: channels
    * ChannelIndexItem
      * State: channels[:id]
* Header
  * ```extra features TBD```
* MessageIndex

#### MessageIndex
MessageIndexContainer + MessageIndex
  * State: channel - messages
    * MessageIndexItem
      * State: messages[:id]
  * MessageForm
    * State: errors.messageForm

#### User Dropdown
* CurrentUserShowContainer + CurrentUserShow
  * State: session - currentUser
  * ```Fancy User Update TBD```

#### Channel Sidebar
* ChannelSidebar
  * ChannelShowContainer + ChannelShow
    * State: channels
  * UserIndex

### UserIndex
* UserIndexContainer + UserIndex
  * State: users
  * UserIndexItem
    * State: users[:id]

#### Channel New
* ChannelFormContainer + ChannelForm
  * State: errors.channelForm
  * ```Extra: UserSearchContainer + UserSearch```
  * UserIndex

#### DM New
* DMFormContainer + DMForm
  * ```Extra: UserSearch```
  * UserIndex

#### Message Thread
* MessageThread + container
  * MessageIndex
