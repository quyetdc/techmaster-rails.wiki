Có 2 phương pháp để mình tạo một ứng dụng chat room
- Sử dụng `polling`: Tức là client sẽ request đều đặn server sau những khoảng thời gian nhất định, ví dụ 5s.
-> Ưu: dễ deploy.
-> Nhược: Client sẽ request liên tục lên server, ngay cả khi không có message mới, và có độ trễ nhất định. Việc scale ứng dụng cũng gặp khó khăn khi có nhiều clients 

- Sử dụng `websocket`: ý tưởng là tạo một connect liên tục, cho phép tương tác 2 chiều giữa client và server. Client ngay khi có thay đổi sẽ thông báo cho server biết, và server sẽ gửi thông điệp đó cho các client khác đang cùng chung một kênh với client này.
-> Ưu điểm: gần như real time, tính đồng bộ và thống nhất cao.

**RAILS** sử dụng **actioncable** để thực hiện công việc này. Defaul thì với môi trường development, Rails sử dụng `async` để communicate giữa client & server, còn production là `redis`

![](https://softcover.s3.amazonaws.com/636/learn_enough_action_cable/images/figures/redis_messages.png)

### Implement a chat room

#### General Ideas
	    + Make a channel to handle WebSocket connections on the server side
	    + Make a CoffeeScript program (room.coffee) for the chat room on the client side (web browser). File này sẽ dùng để bắt các sự kiện như kết nối với channel, speak to channel.

--> We need a Room channel
	+ create a router, like `/cable`, to transmit information between client & server
	+ allow `room.coffee` to listen to "room_channel"
	+ Create speak function in `room.coffee` to send data to server
	+ On server, tạo 1 channel có nhiệm vụ bắt dữ liệu và truyền tới các client khác
	+ Create a subscription on client to catch message và hiển thị lên web

#### Implementation
 - Step 1: Generate Message resource
```
rails g model message content:text user:references
```
And add associations `1-n` to `User` and `Message`

 - Step 2: Create a route for channel and add resources for messages
```
# routes.rb

mount ActionCable.server, at: '/cable'

resources :messages
```

 - Step 3: Generate Channel room 

```
rails g channel Room
```

 - Step 4: Uncomment #stream_from in `room_channel`
 - Step 5: Create `index` action in `MessagesController`
```
class MessagesController < ApplicationController
  before_action :authenticate_user

  def index
    @messages = Message.order(:created_at).last(50)
    @message  = @current_user.messages.build
  end
end
```
 - Step 6: Create a view at `/messages`, to fetch messages and to send message

```
# app/views/messages/index.html.erb
<div id="messages" class="messages">
  <div id="messages-table" class="messages-table">
    <% if @messages.any? %>
        <%= render @messages %>
    <% end %>
  </div>
</div>

<div class="message-input">
  <textarea data-behavior="room_speaker" data-userid=<%= @current_user.id %>
      data-username=<%= @current_user.username %>
      name="message[content]" id="message_content">
  </textarea>
</div>

# app/views/messages/_message.html.erb

<div class="message">
  <div class="message-user">
    <%= message.user.username %>:
  </div>
  <div class="message-content">
    <%= message.content %>
  </div>
</div>
```

 - Step 7: Make client speak to server when user send a message 

```
# app/assets/javascripts/channels/room.coffee

App.room = App.cable.subscriptions.create "RoomChannel",
  connected: ->
    # Called when the subscription is ready for use on the server
    console.log('connected')

  disconnected: ->
    # Called when the subscription has been terminated by the server
    console.log('disconnected')

  received: (data)->
    # Called when there's incoming data on the websocket for this channel
    console.log('received')
    console.log(data)

  speak: (message, user_id, username) ->
    console.log(message, user_id, username)
    @perform 'speak', message: message, userid: user_id, username: username

$(document).on 'keypress', '[data-behavior~=room_speaker]', (event) ->
  if event.keyCode is 13 # return/enter = send
    App.room.speak event.target.value, $(this).data("userid"), $(this).data("username")
    event.target.value = ''
    event.preventDefault()

```

 - Step 8: Broadcast to all clients through channel and create new message 

```
# app/channels/room_channel.rb
class RoomChannel < ApplicationCable::Channel

  def speak(data)
    ActionCable.server.broadcast "room_channel", message: data['message'], username: data['username']
    Message.create(user_id: data['userid'], content: data['message'])
  end
end
```

- Step 9: Insert new message to all clients which are listening to the channel 

```
# app/assets/javascripts/channels/room.coffee
App.room = App.cable.subscriptions.create "RoomChannel",
  received: (data)->
    # Called when there's incoming data on the websocket for this channel
    console.log('received')
    console.log(data)

    unless data['message'].blank?
      $('#messages-table').prepend '<div class="message">' +
          '<div class="message-user">' + data["username"] + ":" + '</div>' +
          '<div class="message-content">' + data['message'] + '</div>' + '</div>'

```

- Step 10: Apply CSS to our application 

```
#messages {
  width: 50%;
  margin: auto;
  position: relative;
  margin-top: 80px;
  background: #eaeaea;
  border: 1px solid #cdcdcd;
  border-radius: 5px;
  padding: 15px;
  line-height: 1.5em;
  max-height: 300px;
  overflow: auto;

  .message {
    margin-top: 12px;
  }
}

.message-input {
  width: 50%;
  margin: auto;
  position: relative;
  margin-top: 30px;
  #message_content {
    width: 100%;
    border: 1px solid #eaeaea;
    border-radius: 5px;
    height: 100px;
    margin-bottom: 20px;
    padding: 12px;
  }
}
```