```js
async function getPeople(page, likedPeople, dislikedPeople) {
    const api_url = `https://api.themoviedb.org/3/person/popular?&page=${page}&${process.env.API_Key}`;

    return fetch(api_url)
    .then((response) => response.json())
    .then((data) => {

        console.log(data)
```
De data API die ik gebruik is van: TMDB. Hier wordt de mensen uit de data gehaald. Per page heb je 20 personen. 

```js
const asianActors = data.results.filter(person => {
  return person.known_for
    .some(item => ["ko", "th", "jp", "ja", "zh"]
    .includes(item.original_language.toLowerCase()))
});
```
Ik filter op asians. In de data heb je bij elk persoon een array met films waar zij ook in spelen. Daar zit de original_language bij in. Dus ik doe: Ga door de .known_for heen en kijk naar de original_language. En stop dan die hele item dan in een nieuwe array. 

```js
const clickedPeople = [...likedPeople, ...dislikedPeople];
const deletedPeople = asianActors.filter(actor => !clickedPeople.some(item => Number(item.id) === Number(actor.id)));

let randomItem;

if (deletedPeople.length > 0) {
  const randomIndex = Math.floor(Math.random() * deletedPeople.length);
  randomItem = deletedPeople[randomIndex];
          
} else {
  const nonLikedResults = data.results.filter(actor => !clickedPeople.some(item => item.id === actor.id));
  
  if (nonLikedResults.length > 0) {
    const randomIndex = Math.floor(Math.random() * nonLikedResults.length);
    randomItem = nonLikedResults[randomIndex];
  } else {
    const randomIndex = Math.floor(Math.random() * data.results.length);
    randomItem = data.results[randomIndex];
  }
}

return [randomItem];
```
De mensen die je geliket en gedisliket hebt, komen in de cookies te staan. Uitleg daarover volgt. Alle like en dislike mensen doe ik bij elkaar in een nieuwe array. 

Bij deletedPeople filter je op de people in asianActors die juist niet dezelfde id's hebben in clickedPeople. 

In de if deletedPeople.length: Laat een random person zien die nog niet is bekeken door de user. Aders: Filter eerst uit de western people die niet is gezien door de user. Laat dan een random person zien uit die data.

```js
function getLikedPeopleFromCookies(req) {
  const likedPeopleCookie = req.cookies.likedPeople;

  if (likedPeopleCookie) {
    const likedPeople = JSON.parse(likedPeopleCookie);
    return likedPeople;
  } else {
    return [];
  }
}
```
Hier wordt de likedPeople uit de cookies gehaald met req. Dat wordt dan geparset in een JSON-object. Hetzelfde gebeurd voor getDislikedPeopleFromCookies. 

```js
app.post('/choice', upload.none(), async function(req, res) {
    const { like, dislike, page } = req.body;
    if (like) {
        // If like button is clicked, add the liked person to the likedPeople cookie
        res.cookie(`likedPeople`, JSON.stringify([...getLikedPeopleFromCookies(req), JSON.parse(like)]));
        console.log('like');
    } else if (dislike) {
        // If dislike button is clicked, add the disliked person's ID to the dislikedPeople cookie
        res.cookie(`dislikedPeople`, JSON.stringify([...getDislikedPeopleFromCookies(req), JSON.parse(dislike)]));
        console.log('dislike');
    }
    
    res.redirect(`/${parseInt(page) + 1}`);
});
```
Als de gebruiker heeft gedisliket of geliket wordt deze functie uitgevoerd. Als de user liket, doe die person dan in de cookies. Dat is hetzelfde voor disliken. redirect dan naar de volgende pagina. 

```html
<form class="like-form" method="POST" action="/choice">
  <input type="hidden" name="page" value="<%= page %>" />
  <button class="dislike" name="dislike" data-id="<%=item.id%>" data-name="<%=item.name%>" value="<%= JSON.stringify({ id: item.id, name: item.name }) %>" type="submit" aria-label="Dislike button">
    <img src="img/icons/cross.svg" alt="Cross icon">
  </button>
  <button class="like" name="like" data-id="<%=item.id%>" data-name="<%=item.name%>" data-profile_path="<%=item.profile_path%>" value='<%= JSON.stringify({ id: item.id, name: item.name, profile_path: item.profile_path }) %>' type="submit" aria-label="Like button">
    <img src="img/icons/heart.svg" alt="Heart icon">
  </button>
</form>
```
Hoe de data wordt mee gegeven wordt in de value gedaan. Hij pakt de data, doet het in een JSON file en geeft het dan zo mee. data attributes is voor de client side voor Gsap. 

