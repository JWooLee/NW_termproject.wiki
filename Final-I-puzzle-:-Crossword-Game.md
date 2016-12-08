-Teammates :
201233326 이정우
201432934 전아름
201433705 이진원

- Main goal
- Joyful learning way for students who study software 
- Evaluate the ability of software and enhance the ability

- Brief description
  user can choose the topic of subjects.
  Server provide a quiz frame and quiz's definition.
  If user click the number of quiz, then the definition comes out, then users can answer questions.
  Server has data that former user's data, so user can know former scores.

- Features :
 Save the definition and words by array in server.
 Calculate the current score and final score, then send to client.
 Save the user information( ID , password , recent 5 scores ) by histogram in server .

- Game steps :

>> Step 1 : Users login or create new ID.
If user already has ID , then input ID / Password and press 'Login' button.
If user doesn't have ID, press "join" to create an ID. After users make their new ID, then their ID , password are stored in server's database. 
check if ID and password are identified within database.


>> Step 2 : Game rooms
User can see the game rooms, some are already playing, and some are availble to play. Also user can create new room. Each room show number of players, and topic of subject. User can choose topic of subject that they need to study and evalute their knowledges. 

>> Step 3 : Starting game "Crossword" !
User entered to the room and game are starting, then server send to users so they can see the quiz format and definition, 
then users answer to questions and current score and rank show.
>> Step 4 : Game ended, then show video-link.
Game ended, student who has the lowest score , You-tube link comes out and user should watch video connect with topic.

- Technology
>> Java swing for JAVA GUI
>> JAVA GUI AWT
>> Database
>> JAVA socket programming : Multi-threading ( chatting )

- Roles

 Jungwoo : Construct server & Find error codes 
 Aleum : Design GUI & client servers
 Jinwon : Construct client servers & DB 

 For Everyone : coding socket programming 

