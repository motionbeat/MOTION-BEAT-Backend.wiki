- 로그인  
socket.on("login", (nickname, cb))  
사용자 로그인 시 데이터베이스에 socketId를 저장하며, online상태를 true로 전환


- 채팅  
socket.on("sendMessage", (message, cb))  
채팅 메시지를  