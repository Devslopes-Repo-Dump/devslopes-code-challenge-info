# Day 5: Chuck Norris Jokes

In this mission you will build the website with random Chuck Norris jokes list. The user will be able to add more jokes by a button click. You will use an external source to get every next Chuck's joke!

[Introduction Video](https://www.loom.com/share/54ac65558b87476bbf138d526fe57d1f?sid=10f2eaa7-c9ec-4652-a8a8-b4a06bc738e2)

## Tools to use

- Javascript
- [Chuck Norris API](https://api.chucknorris.io/)

## Learning Goals

- Fetching data from a public API
- Creating cards from fetched data
- Adding event listeners to DOM elements

## Instructions

### Setup

- [ ] Download the project, unzip the folder and move it to the projects root folder
- [ ] Open the project in VSCode
- [ ] Check the initial code (HTML & CSS) to be presented

### For the scripts.js file

- [ ] Update the getChucksJoke() function to:
  - [ ] take the url as the functions argument
  - [ ] return the fetched url and then:
    - [ ] convert the response into json data with json() method
    - [ ] return the data
  - [ ] Or catch and log the error in case the promise rejects
- [ ] Update the createCard() function to:
  - [ ] await for the getChucksJoke to resolve and return the joke into the data constant
  - [ ] Select the cards container by the class of "cardsContainer"
  - [ ] Create the card element and set attribute of 'class' with the value of 'card'
  - [ ] Update the card element inner text with the Joke value
  - [ ] Append the cards container with the new card
- [ ] Select the button HTML Element by it's id of "next"
- [ ] Update the button's event listener callback code to:
  - [ ] Invoke the createCard() function with the url argument passed
  - [ ] Disable the button once it is clicked
  - [ ] Enable the button once the new joke is successfully added to the web page

## Cheating zone

[Solution Video](https://www.loom.com/share/d92483551631407d92cdc5fae1d86912?sid=3d030735-7f2f-412f-8503-53dab06bedad)
