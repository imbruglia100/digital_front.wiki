```
{
  session: {
    user: {
      id: 1,
      username: "Demo",
      email: "Demo@aa.io",
      password_hash: "password",
      created_at: "10-10-2020",
    },
  },
  stores: {
    allStores: {
      1: {
        id: 1,
        owner_id: 1,
        name: "Some store",
        description: "Blah",
        type: "Technology",
        store_img_url: "#img",
        store_banner_url: "#img",
        created_at: "10-10-2020",
      },
      2: {
        id: 2,
        owner_id: 2,
        name: "Some store2",
        description: "Blah",
        type: "Technology",
        store_img_url: "#img",
        store_banner_url: "#img",
        created_at: "10-10-2020",
      },
      isLoading: false,
    },
    selectedStore: {
      id: 1,
      owner_id: 1,
      name: "Some store",
      description: "Blah",
      type: "Technology",
      store_img_url: "#img",
      store_banner_url: "#img",
      created_at: "10-10-2020",
      isLoading: false,
    },
  },
  products: {
    allProducts: {
      1: {
        id: 1,
        store_id: 1,
        title: "Cool Product",
        description: "Works great!",
        price: 10,
        stock_amount: 300,
        product_img: "#img",
        created_at: "10-10-2020",
      },
      2: {
        id: 2,
        store_id: 1,
        title: "Cool Product2",
        description: "Works great!",
        price: 10,
        stock_amount: 300,
        product_img: "#img",
        created_at: "10-10-2020",
      },
      isLoading: false,
    },
    selectedProduct: {
      id: 1,
      store_id: 1,
      title: "Cool Product",
      description: "Works great!",
      price: 10,
      stock_amount: 300,
      product_img: "#img",
      created_at: "10-10-2020",
      isLoading: false,
    },
  },
};

```