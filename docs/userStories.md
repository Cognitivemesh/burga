---
name: Burga User Stories
title: Burga User Stories
---

This document describes all the *User Stories* for building the **Burga** product.

## Initialize a GIT Repository

* As a product end user, I would like to initialize a local repo at GIT at a folder of my local computer. This local git repo stores all the content of my presentation. This *local git* is automatically created.
* As a product end user, I would like to synchronize my local repo at GIT with my Github account and/or my Gitlab account.
* As a product end user, I would like to.

## Components

All the components have been using **React**.

> Make sure you have react and react-dom with versions >= 16.8.0 installed as dependencies.

### React-Action-Title

The *action title* of the presentation it shows the slide action-title of the slide. It is based on the action-title field of the slide.

```js

<actionTitle>
</actionTitle>

```

### Deck-Topic-Navigator

 A hierarchical topic Navigator which orders the topics discussed. It can be ordered by Tag. It shows a field of the topics discussed.  Each has a link to the slide which starts the tag and the topic.

### Deck-Page-Number

A **placeholder** where to put the current slide number (or section) or the total number of sections based on the active tags. Include some specific tags: Public (default), Executive (add),  DeepDive (Notes).

The **deckpagenumber** goes inside the layout.

This should go at the footer of the presentation.

### Deck-Slide-Progress

Put a progress calculation of the slides based on Section/Total Number of sections based on the active tags. Public (default), Executive (add),  DeepDive (Notes)

### Deck-Slide-Tags

Tag all your sections / Slides with the topics described at your slides. Create then different slides routes based on your slides: Public (default), Executive (add),  DeepDive (Notes), a deliverable, project.

### Deck-Slide-Date-Created

Read when the tag has been created, that is when the presentation was created. In the case of the standard presentation, it was Public, when it was created. The other tags need to be created with the cli.

### Scrollable Section

* [how to create horizontally scrollable sections with flexbox](https://medium.com/flexbox-and-grids/how-to-create-horizontally-scrollable-sections-with-flexbox-60d860f539b2)

### Slide-icons

* [fontawesome](https://fontawesome.com/)

### Slide-nav

* [IntroJS](https://introjs.com/example/hello-world/withProgress.html)
* [React Joyride](https://github.com/gilbarbara/react-joyride)

### Slide-Charts

* React-waterfall-chart: It shows the difference between two figures.
* [react svg pan zoom](https://github.com/chrvadala/react-svg-pan-zoom)

## CLI Actions

### VersionCommitted

* It updates the version, it consolidate all the actions titles at the storytelling analytics and updates all tags navigations.

### CreateMainTheme

A Theme could be different depending on the objective of the presentation. There are different themes:

* **To present a Product:** Show why this product is better than others.
* **To present a Request for proposal**
* **To present in a project bid**. A project bid is structured following a template. How will participate at the projects, what are skills needed and how they fit in that skill description.

### BuildSummarizedTheme

### CreateTopic

A presentation is design to provide insights, information and data. A presentation could be a way to inform or even to persuade them. That is why is also used in commercial areas.  This data, insights and information is structured in topics which follow a storyline.

Topics (or themes) allow to synthesize and structure your idea. To create a topic we can cluster our ideas, and organize then in groups, the groups of ideas are sorted. Then once sorted, we summarized in a single idea.

Inside the topics, there is a set of concepts and arguments. These concepts and arguments are proven by the data, insights cover at the slides.

These topics are a part of your storyline, there are a maximum number of topics included at our storyline.

This story (horizontal flow) is structured in concepts within the topics (vertical flow) The slides are the facts (data) and analysis (insights). The facts and this analysis needs to be summarized in the actions titles. The story is told through the action titles, structured in topics and then explained on the slide contents. The slide content are the supporting evidences of the arguments which support the main theme or message.

### CreateTag

This action is a command for creating **tags**. **Tags** have multiple functionalities at **Burga**:

* A tag can have a Theme. A theme is related with the objetive of the presentation.

A tag, create a Route under which are organized the topics and the slides. By default, all the topics are organized by the public tag and accesible through the “Public” Route.

### CreateSlide

This action creates a new slide. This is similar to Powerpoint, Google Slides.

* Create Action Title: Determine what is the take away from the story. The title match the concept.
* Data acts a an argument of the supported content.

## API Backend

These are the microservices included at the API Backend

### ActionTitleAnalyzer

This tool get a json file with all *metadata.json* and it parse it and concatenate it. Once it concatenate, it tokenize it. It does the count of the entities to find (keywords).

### ActionTitleComparative

This is a subscription only feature. It perform comparative action between version of the *metadata.json* . It create a comparative between versions of **action title**.

### ActionTitleFeedback

Provide suggestions about how to improve the **actions titles** included in each slide. Advanced feature.

### Account

Provide an action of **sign up**, **sign in**,  **account**.

## Pending Actions

* [ ] Install a Live-Server http server
* [ ] Create a docs file which can be filled manually, using CLI or through an API.
* [ ] Install d3 force layout - Build small examples
* [ ] Create lunrjs configuration file using CLI
* [ ] Create documents configuration file

## References

* [Git Init](https://www.sitepoint.com/javascript-command-line-interface-cli-node-js/)
* [User Stories with Gherkin](https://medium.com/@nic/writing-user-stories-with-gherkin-dda63461b1d2)
