Message Board

Introduction

Detta projekt är en meddelandebrädapplikation som byggs med HTML, CSS, JavaScript, jQuery och andra teknologier. Meddelandebrädan tillåter användare att skicka meddelanden ochvisa alla meddelanden i en trådliknande format.

## Teknologier som används
1. HTML: Används för att skapa strukturen på webbplatsen
2. CSS: Används för att styla webbplatsen
3. JavaScript: Används för att lägga till interaktivitet och dynamisk funktionalitet till webbplatsen
4. jQuery: Används för att förenkla användningen av JavaScript på webbplatsen
5. Firebase: Används till backend

## Funktioner
1. Användare kan skicka ett nytt meddelande
2. Användare kan visa alla meddelanden i en trådliknande format
3. Användaren kan söka på inlägg
4. Animinationer


##Setup
1. Forka repot och klona det lokalt.
2. Öppna projektet i Visual Studio Code eller annan IDE och öppna index filen med Live Server.

##Bidragsgivning
1. Forka repot
2. Skapa en ny branch för din funktion
3. Gör ändringar och committa dem
4. Öppna en pull request

##Licens
Detta projekt är open source.

##Support
Om du har några frågor eller behöver hjälp med projektet, öppna en issue på GitHub-repo.

Credits

https://github.com/Felwo
Search funktion.

``` diff 
-----HTML

<title>Slutprojekt VS</title>
  </head>
  <body>
    <div class="search-box">
      <input type="text" id="search-input">
      <button id="search-btn">Search</button>
      <label id="search-result-count"></label>
      <p class="search-error-text"></p>
    </div>

    <div id="search-results-container"></div>
    <div class="messageContainer"></div>
    <div id="message-popup-btn-container">
      <button id="messagePopUpBtn">
44
[firebase/js/script2.js](https://github.com/RobinGrit22/Versionshantering-slutprojekt-grupp/commit/5a498c40ba30c4b2248ac8935d1684444a3d8ef0#diff-102c43c6243ea6169b69e32f0561ea27cc8391efa6182a408c848f1d6c686403)
@@ -118,4 +118,46 @@ $('#send').click(function(event){
    onlyOnce: true
  });

----JS
//Search functions, display in a container and show the total hits of matching word
onValue(ref(database, '/posts/'), (snapshot) => {
  const searchInput = document.querySelector('#search-input');
  const searchBtn = document.querySelector('#search-btn');
  const searchErrorText = document.querySelector('.search-error-text');
  const searchResultsContainer = document.querySelector('#search-results-container');
  const searchResultCount = document.querySelector('#search-result-count');

  searchBtn.addEventListener('click', searchMessages);

  function searchMessages() {
    const searchQuery = searchInput.value.toLowerCase();
    if (searchInput.value <= 0) {
      searchResultsContainer.innerHTML = '';
      searchResultCount.innerText = ``;
      searchErrorText.innerText = 'No inputs';
    }
    else {
      const filteredMessages = [];
      snapshot.forEach(childSnapshot => {
        if (childSnapshot.val().message.toLowerCase().includes(searchQuery.toLowerCase()))
          filteredMessages.push(childSnapshot);
      });

      searchResultsContainer.innerHTML = '';

      //Add classes or id to style inside this foreach loop
      filteredMessages.forEach(function (childSnapshot) {
        const childData = childSnapshot.val();
        const childKey = childSnapshot.key;
        const messageDiv = document.createElement('div');
        messageDiv.innerText = childKey + ": " + childData.message;
        messageDiv.style.backgroundColor = childData.color;
        messageDiv.classList.add("messageCard");
        searchResultsContainer.appendChild(messageDiv);
      });

      searchResultCount.innerText = `${filteredMessages.length} matching results`;
      searchInput.value = '';
      searchErrorText.innerText = '';
    }
  }
});

```

https://github.com/Kolegaaa
Ljud funktion

``` diff  
-----JS
@@ -1,8 +1,10 @@
// Hide-show messagePostContainer
const audio = new Audio("https://www.fesliyanstudios.com/play-mp3/779");

$('#messagePopUpBtn').click(() => {
    $('.messagePostContainer').removeClass('inactive');
    $('.messagePostContainer').addClass('active');
    audio.play();
})

$('#back').click( () => {
@@ -13,4 +15,5 @@ $('#back').click( () => {
$('#send').click ( () => {
    $('.messagePostContainer').removeClass('active');
    $('.messagePostContainer').addClass('inactive');
    audio.play();
})

https://github.com/annasundbergg
Counter funktion

``` diff 

----HTML

@@ -55,6 +55,7 @@ <h4>Start a new message</h4>
        <input type="text" id="name-input" name="name" />
        <label for="message">Message</label>
        <textarea id="message-input" name="message"></textarea>
        <div id="counter"></div>
        <button id="send" type="submit">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#000000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 15v4c0 1.1.9 2 2 2h14a2 2 0 0 0 2-2v-4M17 8l-5-5-5 5M12 4.2v10.3"/></svg>
          <h4>Send</h4>
  20  
[firebase/js/script.js](https://github.com/RobinGrit22/Versionshantering-slutprojekt-grupp/commit/27b31114f032d121d8803183de076139af5e2400#diff-194fa9be748f0705e9cf635446d9882f1f6a5ae313f8536bb65726e5612f155f)
@@ -55,4 +55,24 @@ let garfAnimation = anime({
  }


----JS
// Showing characters remaining
const messageInput = document.getElementById("message-input");
const counter = document.getElementById("counter");

counter.innerHTML = "Characters remaining: 500";

messageInput.addEventListener("input", function () {
    // Get the message length
    let messageLength = messageInput.value.length;

    // Update the counter
    counter.innerHTML = "Characters remaining: " + (500 - messageLength);

    // Check if the message length is greater than the limit
    if (messageLength > 500) {
        messageInput.value = messageInput.value.substring(0, 500);
        counter.innerHTML = "Characters remaining: 0";
    }
});