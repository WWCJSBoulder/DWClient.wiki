This is an attempt to create a React Native [Dreamwidth](http://dreamwidth.org/) client.  While there's already several attempted clients, nothing to my knowledge has been released, and most focus on either Android or iOS and are not easily ported to the other.

### Technical Project Setup Items:

* Spike on [Pepperoni](https://github.com/futurice/pepperoni-app-kit)
* Vagrant dev environment?
* React Native
* Testing (Jest?)
* CSS framework (SASS? LESS?)
* Look into API usage-- if we have our own api service, we can make it very easy to switch out the current API for a future API, potentially, may want to think about [web scraping instead of using the old API](https://dwim.dreamwidth.org/739.html), see also [node web scraping with javascript](https://egghead.io/playlists/node-web-scraping-with-javascript?utm_content=buffer4d13e&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)
* Git usage and release strategies
* Documentation (JSDocs?)

### Roadmap:

Release 1:

Create client using TDD that can log in a single user and display their reading filters with a clean and fast interface.

#### Features
* log in single user via username
* log in multiple users via username
* log in via openID
* read from default friends feed
* read from filters
* read from network
* potentially allow cross-login aggregate feeds so that a user with two accounts logged in could view both default friends views integrated as one view and respond from either account (assuming that account has access to the post)
* write a new post in journal
* write new post in community
* write/reply to a new comment
* support markdown for text entry
* select userpics
* select security
* select other metadata (tags, mood, music [potentially reading from system player], comment screening, crossposting, entry link, age restriction, date, etc)
* upload/manage photos
* upload/manage userpics
* manage read/access filters
* read notifications
* delete posts
* search journal/site for keywords
* edit profile
* edit non site-specific visual settings (ignore themes and site schemes)
* allow some degree of theming of the client (at least allow color change for foreground/background)
* push notifications
* search site for interest/etc