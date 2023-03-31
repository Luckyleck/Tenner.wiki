## The Front-end Routes

`/` : splash page  
- `<NavBar/>` : The navbar that will include the search component
- `<Login/>` : The login/create account modal
- `<GigPreview/>` : Some high rated gigs

`/users/:userId` : user profile page  
- `<Profile/>` : Profile info and photo
- `<Reviews/>` : 

`/gigs` : list of gigs  
- `<NavBar/>` : The navbar that will include the search component
- `<GigsIndex/>` : List out all the gigs with `<GigIndexItem/>`

`/gigs/:gigId` : A page of a single gig
- `<GigShow/>` : The Gigs info (Description, photos)
- `<SellerProfile/>` : Info about the seller



> These routes are subject to change through the course of development







