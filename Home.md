How to use our SDK:

Your player must inherit the iPlayer interface.

 
```javascript
var myPlayer = getYourPlayerObject();

myAdTest = new telllSDK.Telll();

// We may do it on the simplest aproach
myAdTest.start(myPlayer);

// or to have more control creating widgets calling buttons 
myAdTest.login(null, function(){
    // create buttons
    $('<input type="button" value="Dashboard">')
        .appendTo('body').on('click', function(){
            myAdTest.showDashboard()
    });
    $('<input type="button" value="Clickbox">')
        .appendTo('body').on('click', function(){
            myAdTest.showClickbox()
    });
    $('<input type="button" value="Movies List">')
        .appendTo('body').on('click', function(){
            myAdTest.showMoviesList(function(m){
                console.log("Movie selected: "+m.getTitle());
                console.log(m);
            });
    });
    $('<input type="button" value="Photolinks List">')
        .appendTo('body').on('click', function(){
            myAdTest.showPhotolinksList()
    });
    $('<input type="button" value="Telll Button">')
        .appendTo('body').on('click', function(){
            myAdTest.showTelllBtn()
    });
    $('<input type="button" value="Mock Player">')
        .appendTo('body').on('click', function(){
             myAdTest.showMockPlayer()
    });
    $('<input type="button" value="Telll Movie Player">')
        .appendTo('body').on('click', function(){
             myAdTest.showMoviePlayer()
    });
    $('<input type="button" value="Youtube Player">')
        .appendTo('body').on('click', function(){
            myAdTest.showYoutubePlayer()
    });
    $('<input type="button" value="Tag Player">')
        .appendTo('body').on('click', function(){
            myAdTest.showTagPlayer(myPlayer)
    });
});


```