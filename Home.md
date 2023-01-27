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

https://github.com/annasundbergg)
Counter funktion