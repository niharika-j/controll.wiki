# ConTroll: YouTube Moderator (Chrome Extension)
#### Niharika Jayanthi

## Part 1- Purpose

ConTroll is a Chrome extension for moderating comments on YouTube. Many videos contain comments intended to provoke or irritate the user. In extreme cases, people like influencers/celebrities who often post videos get slandered with profanities and receive death threats. It can often disturb the reader.

ConTroll can hide comments which contain swear words. It also allows a user to personalize their list of blocked words. With this feature, users can update the extension over time to fit their needs.


## Part 2- Interaction

1. When the user installs the extension the first time, the extension is capable of hiding comments containing profanities. The extension’s icon is visible in the tool bar and is enabled only when the user is on YouTube. When watching a YouTube video, user must scroll down to first load the comments. After the comments are loaded, user can click on the ConTroll icon and click on ‘Hide Comments’ button. This will scan the currently loaded comments and hide the ones which have words that are blocked by the extension.
2. On clicking the icon of the extension, the user can enter a word that they want the extension to block in future. On clicking ‘Add Word to Blocklist’, the word in the input field is added to the user’s blocklist. The current list of comments are updated to hide that word.
3. When the users are reading comments without the extension popup open, and come across a word they do not like, they can select that word and right click to open the context menu. In the context menu, they can select the option ‘Add this word to block list’ to add that word. The comments with that word will be hidden.
4. The users can take a look at their personal block list of words in the options page. By right-clicking on the extension icon in toolbar, users can select ‘Options’ item to open the extension’s options page. There, they can also remove words from block list.

## Part 3- External Tools

#### JQuery
To make coding *.js files simpler.

#### Chrome Extension API
APIs like storage, tabs and context menus were used to add features to the extension like personalized block list and quick add to block list by selecting block option from the context menu.

## Part 4- Iterations

In the original design, the extension was supposed to work on all pages like a browser action extension. After starting the project, it changed to a page action extension for YouTube, because that website had more user need for content moderation than other websites.

## Part 5- Challenges

The biggest challenge I faced was that YouTube does not load comments until the user scrolls down to the comment section. Due to this, I had to change the design of my extension to making the user initiate the action of hiding comments. In future, I would try to find a way to automatically detect when comments are loaded.