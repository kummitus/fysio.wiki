# Architecture
## Back-end

Back-end is Ruby on Rails project. It serves API endpoints that are consumed by the React-based client. 


- app/
  - models/
    - author.rb
    - category.rb
    - layer.rb
    - link.rb
    - publication.rb
    - user.rb

## Front-end

Front-end is a single page React application, that fetches content from the Rails back-end.

Base Component structure is as

- public/
  - index.html
- src/
  - index.js
  - App.js
  - Components/
    - IndexView/
    - Layer/
    - LayerList/
    - NavBar/
    - Publication/
    - PublicationTable/
    - Category/
    - CategoryList/