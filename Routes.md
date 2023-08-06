Frontend Routes: 
- Landing Page: "/"
- Login Page: "/login"
- Signup Page: "/signup"
- Servers: "/:userId/servers"
- Single Server: "/:userId/servers/:serverId"
- Single Channel: "/:userId/servers/:serverId/channels/:channelId"
- DevTeam: "/ourDevTeam"


Backend Routes:

Auth Routes: '/api/auth'
  -Authenticate:'/'
  -Login: '/login'
  -Logout: '/logout'
  -Sign up: '/signup'
  -Unauthorized:'/unauthorized'

User Routes: '/api/users'
  -Login:'/'
  -User:'/<int:id>'

Server Routes: '/api/servers'
  -Servers:'<int:id>'
  -Single Server:'/<int:id>/<int:serverId>'
  -Create Server: '/new'
  -Edit Server:'/edit/<int:serverId>'
  -Delete Server:'/delete/<int:serverId>'

Channel Routes: '/api/channels'
  -Channels:'/<int:id>/<int:serverId>'
  -Single Channel:'/<int:channelId>'
  -Create Channel:'/<int:serverId>/new'
  -Edit Channel:'/edit/<int:channelId>'
  -Delete Channel:'/delete/<int:channelId>'

Message Routes: '/api/messages'
  -Messages:'/<int:id>/<int:channelId>'
  -Delete Message:'/<int:messageId>/delete'
  -Create Reaction:'/<int:id>/channel/<int:channelId>/<int:messageId>/reaction/new'
  -Delete Reaction:'/<int:id>/<int:channelId>/reaction/<int:reactionId>/delete'