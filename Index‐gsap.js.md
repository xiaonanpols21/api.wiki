Gsap kan alleen via de client. Als de animatie klaar, is post dan de form. Maar dat kan niet zo gemakkelijk. Want de data gaat via de server. Dus de data moet mee gegeven worden van de client naar de server. 

```js
form.addEventListener("submit", function (e) {
  e.preventDefault();
  const likeStatus = e.submitter.getAttribute('name')
  const formData = new FormData(e.currentTarget)

  const likeObject = {
    id: e.submitter.dataset.id,
    name: e.submitter.dataset.name,
    profile_path:  e.submitter.dataset.profile_path
  }

formData.append(likeStatus, JSON.stringify(likeObject));   
``` 
prevent de form fan submitten eerst. Haal daarna de status op van de button. Dat kan zijn: like of dislike. formData: maak een niew object aan met de data die wordt mee gegeven. 

likeObject: maak een object aan met de data die wordt meegegeven. .append: Voeg de 'likeStatus' en het 'likeObject' toe aan de FormData. 

```js
function submitForm(formData) {
  const page = formData.get('page')

  fetch('/choice', {method: 'POST', body: formData})
    .then((res) => {
      if (res.ok) {
        window.location = `/${parseInt(page) + 1}`
      }
     })
}
```
Functie met formData wordt gemaakt. Met page haal je de page number op waar je bent. 

Met fetch haal je de data op die in de formData staat. en ga je naar de volgende pagina wanneer de user heeft geliket of gedisliket. 