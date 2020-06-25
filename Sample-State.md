# Sample State

```javascript
initialState: {
  siteIsLoading: true/false,
  formIsLoading": true/false,
  permissions: "NOT_LOGGED_IN"/"LOGGED_IN",
  userId: 1,
  username: "jaychoi",
  userEmail: "jaychoi@email.com,
  plantsPublic: [
    {
      id: 51,
      name: "small sentinel propagations",
      notes: "from albert lee's collection",
      hidden: false,
      water: "2020-06-13T02:03:02.293Z",
      image: "https://placeimg.com/320/240/nature",
      image_id: -1,
      user_id: 1,
      created_at: "2020-06-13T02:02:33.509Z",
      updated_at: "2020-06-13T02:02:36.702Z",
    }
  ],
  plantsUser: [
    {
      id: 4,
      name: "fiddle leaf fig",
      notes: "costco",
      water: "2020-06-23 18:10:53",
      hidden: false,
      image: "https://res.cloudinary.com/diekjezbk/image/upload/...",
      image_id: 2,
      user_id: 1,
      created_at: "2020-06-01 23:32:40",
      updated_at: "2020-06-23 18:10:37",
    }
  ],
  plantDetail: {
    id: 11,
    name: "ficus bonsai",
    notes: "ikea",
    water: null,
    hidden: false,
    image: "https://res.cloudinary.com/diekjezbk/image/upload/v1591073143/jwettxdwekpyy47vyzze.png",
    imageId: 9,
    imagePublicId: "",
    ownerId: 1
  },
  displayUserPlants: true/false,
  plantsNeedRefresh: true/false,
  errors: null,
}
```