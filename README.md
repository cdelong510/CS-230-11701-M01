# Draw It or Lose It Software Design

This repository holds my software design document for **Draw It or Lose It**, a game application for the client The Gaming Room.

## Reflection

### The client and their software requirements

The client was **The Gaming Room**, a company with an Android-only game called Draw It or Lose It. Teams guess a puzzle while the app slowly renders a stock drawing, and other teams get a chance to steal if time runs out. The Gaming Room wanted to grow the game into a **web-based, multi-platform application** that runs in browsers on Windows, Mac, Linux, iOS, and Android. The game needed to support:

- One or more teams per game, with multiple players on each team
- Unique names for games and teams, so users can check whether a name is taken
- Only one instance of the game service in memory at a time, with a unique ID for every game, team, and player

### What I did particularly well

I think the strongest part of my documentation was connecting the design patterns to the client's actual requirements. I explained how the **singleton pattern** ensures only one `GameService` exists, and how the **iterator pattern** checks existing names before a new game or team is created. My platform evaluation also went beyond "which OS is best." It covered server hosting options, licensing costs, browser testing, and how many development teams would be needed. That gives the client the information they need to make a real decision.

### How the design document helped with the code

Writing the design document first meant I knew what every class was responsible for before I wrote it. The UML domain model showed that `Game`, `Team`, and `Player` should all inherit from a shared `Entity` class, so the ID and name logic lived in one place instead of being repeated. Listing the design constraints up front also made me think about problems like thread safety and memory cleanup early. Those would have been much harder to fix after the code was written.

### What I would revise

I would revise the **Evaluation** section. My first version of the table was short and didn't cover licensing costs or development considerations in enough detail. I expanded it, but I would improve it further by adding sources for the pricing and cloud-hosting claims and by putting the cost comparison into its own small table. Prices and licensing terms change often, so citing current sources would make the document more trustworthy to the client.

### Interpreting the user's needs

I read the client's requirements as a list of problems their players would actually run into. Players on different devices need the same experience, so I recommended keeping the game logic on the server and using a responsive HTML client. Players need fair timing, so the server owns the clock and the drawings are rendered from images that are already loaded. Players need unique team names, so the server is the single authority for name checks.

Considering the user's needs is important because software that works technically but doesn't fit how people use it still fails. If the game lagged on phones or let two teams take the same name, players would leave, no matter how clean the code was.

### My approach to software design

I started by breaking the client's request into business requirements and technical constraints. Next, chose design patterns that fit specific requirements, and evaluated platforms against the client's goals. In the future I would use the same steps for a similar application, and I would add:

- **User stories and use cases** to make sure every feature traces back to a real user need
- **Early prototypes** to test risky parts like real-time timing before committing to a design
- **Comparison tables with cited sources** when evaluating platforms, tools, or vendors
- **Regular reviews with the client** so misunderstandings are caught while they are still cheap to fix
