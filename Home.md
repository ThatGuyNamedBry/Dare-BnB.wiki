Welcome to the API-Project wiki!
## Reflection Prompts
- Was there something that you really struggled with and had to come up with a
  creative solution for?

I struggled with how an online database may handle data differently from my local sqlite database. I had to go back and refactor my route handlers to lazy load the data instead of utilizing Sequelize to it's full capabilities. 

- Is there any code logic or syntax that you're proud of? Is there any code that works, but you think could use improvement? Explain why.

I was proud of how neat and tidy my code was when using aggregate functions. Some of them broke when deployed live, but I was able to get some to work still. I like utilizing these type of functions to make my code look cleaner as it is usually noticeably cleaner/shorter code snippets. 

- Is there any section of code that you think is particularly clean/maintainable?

My get requests are pretty solid for the most part. Most of them I don't think can be refactored to be any more concise without losing functionality. 

- Was there anything you did to make the code DRYer?

I can identify areas in my code that I can DRY up and I saw this happening in real time. My main focus wad to ensure functionality at first, and just noted where I could DRY up my code to go back to correct later.

- What did you struggle with most during the project (time management, querying,
  etc.)? What lessons will you carry with you to your next project to reduce that struggle?

I struggled on where to start. I get overwhelmed when not given instructions sometimes, so to have to go without instructions on a daily basis was difficult for me to overcome. The lesson I learned is just ask for clarification and talk it through with someone. Sometimes just getting your thoughts said out loud can help understand your next steps.

- What did you learn about yourself as a solo programmer?

I can get distracted but I am also capable of accomplishing the tasks if I am determined to do so. 

- Is there something you would have done differently if you were to do it over
  again?

I would reach out earlier next time as I waited one day too late to ask for clarification, where if I would've asked right when I got stuck I could've completed a day earlier.

- Is there something you would like to have done but didn't have the time to do? How would you have approached that feature or task?

I want to make an authentication function to verify if current user. I then can call it inside my different route handles instead of repeating that chunk of code every route handle.

- Was there a moment that you wanted to give up, but you pushed through? How did
  you keep yourself going?

I was overwhelmed at the end of day two, but I thought about my future and where I want to be in life and knew I had to figure it out. 

- Is there something that you're excited about working on more in the future?

I can't wait to style this thing and see things in my browser versus just backend JS objects printed to the console.

- What did you learn about backend development?

I learned a lot of the code is repeated so once you get the fundamentals down, you can start tackling each route handler with a similar approach. 

- What parts of backend development are a good fit with your interests and goals? What parts are not?

Route handlers are fun to work on and give you satisfaction when you get them working and get the data back you are looking for which was fun for me. Building the validators and the associations for the database are not particularly my favorite but I did get a better understanding on how they work.  

- If you were given a similar project to do now, do you think you could do it
  independently without an instructor? If not, how can you approach the next
  project with that in mind as one of your project completion goals?

I could replicate most of it, I might just struggle with some associations in the database as that is what took me the longest. 

- Is there any advice you could give to another developer looking to do the same
  thing as you?

Don't give up and keep persevering, you can do it!