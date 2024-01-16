### To create a breadcrumbs in ```ReactJs```

Create ```App.js``` file

```
import React from 'react'
import ReactDOM from 'react-dom'
import {BrowserRouter, Routes, Route} from 'react-router-dom'
import Home from '../src/components/home'
import ProductListing from '../src/components/products'
import ProductDetail from '../src/components/product-details'
import Breadcrumbs from '../src/components/breadcrumbs'
import '../src/styles.css'

function App() {
  return (
    <BrowserRouter>
      <Breadcrumbs />
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/products" element={<ProductListing />} />
        <Route path="//products/:id" element={<ProductDetail />} />
      </Routes>
    </BrowserRouter>
  )
}

ReactDOM.render(<App />, document.getElementById('root'))
```

Create ```Home.js```

```
import React from 'react'
import {Link} from 'react-router-dom'

const Home = ({}) => {
  const [trending, setTrending] = React.useState([])
  React.useEffect(() => {
    fetch('https://dummyjson.com/products?limit=6')
      .then((res) => res.json())
      .then((res) => setTrending(res.products.slice(0, 6)))
  }, [])
  return (
    <div>
      <h2>Home Page</h2>
      <div className="product-grid">
        {trending.map((product) => (
          <div className="product-card" key={product.id}>
            <Link to={`/products/${product.id}`}>
              <img src={product.thumbnail} />
              <h2>{product.title}</h2>
              <p>${product.price}</p>
            </Link>
          </div>
        ))}
      </div>
      <Link to="/products">
        <button>Show All Products</button>
      </Link>
    </div>
  )
}
export default Home

```

Create ```products.js``` file for Products Listing

```
import React from 'react'
import {Link} from 'react-router-dom'

const ProductListing = ({}) => {
  const [trending, setTrending] = React.useState([])
  React.useEffect(() => {
    fetch('https://dummyjson.com/products')
      .then((res) => res.json())
      .then((res) => setTrending(res.products))
  }, [])
  return (
    <div>
      Product Listing
      <div className="product-grid">
        {trending.map((product) => (
          <div className="product-card" key={product.id}>
            <Link to={`/products/${product.id}`}>
              <img src={product.thumbnail} />
              <h2>{product.title}</h2>
              <p>${product.price}</p>
            </Link>
          </div>
        ))}
      </div>
    </div>
  )
}

export default ProductListing

```

Create ```products-details.js``` file 

```
import React from 'react'
import {useParams} from 'react-router-dom'

const ProductDetail = ({}) => {
  const {id} = useParams()
  const [product, setProduct] = React.useState([])
  React.useEffect(() => {
    fetch(`https://dummyjson.com/products/${id}`)
      .then((res) => res.json())
      .then((res) => setProduct(res))
  }, [])
  return (
    <div>
      Product Detail
      <div style={{display: 'flex'}} key={product.id}>
        <img style={{height: 300, marginRight: 20}} src={product.thumbnail} />
        <div>
          <h2>{product.title}</h2>
          <p>${product.price}</p>
        </div>
      </div>
    </div>
  )
}
export default ProductDetail

```

Create ```breadcrumbs.js``` file

```
import React from 'react'
import {Link, useLocation} from 'react-router-dom'

const Breadcrumbs = () => {
  const {pathname} = useLocation()
  const paths = pathname.split('/').filter((x) => x)
  return (
    <div>
      {pathname !== '/' && <Link to="/">Home</Link>}
      {paths.map((path, index) => {
        if (index === paths.length - 1) {
          return <span key={index}>/{path}</span>
        }
        return (
          <Link key={index} to={`/${path}`}>
            /{path}
          </Link>
        )
      })}
    </div>
  )
}
export default Breadcrumbs

```
###Screenshorts

###Home Page. Here breadcrumb will not be visible:
<img width="866" alt="Screenshot 2024-01-16 at 1 20 42 PM" src="https://github.com/salimakhtar92/ReactJs/assets/42136495/a1583e87-a079-4705-92db-bcddb150a3f0">

### Product Listing Page. You can see breadcrumb here ```Home/Products```
<img width="863" alt="Screenshot 2024-01-16 at 1 21 25 PM" src="https://github.com/salimakhtar92/ReactJs/assets/42136495/b46e8117-1b85-4689-8daa-7a6fccf5694f">

Product Details Page. You can see breadcrumb here ```Home/Products/1```

<img width="866" alt="Screenshot 2024-01-16 at 1 21 51 PM" src="https://github.com/salimakhtar92/ReactJs/assets/42136495/1dcee13d-7e59-48e2-8fba-5179c21f582b">
