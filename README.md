{
  "name": "godzaprl-store",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev -p 3000",
    "build": "next build",
    "start": "next start -p 3000"
  },
  "dependencies": {
    "next": "14.0.0",
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "tailwindcss": "^4.0.0",
    "autoprefixer": "^10.0.0",
    "postcss": "^8.0.0",
    "clsx": "^1.2.1"
  }
}
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./pages/**/*.{js,jsx,ts,tsx}",
    "./components/**/*.{js,jsx,ts,tsx}"
  ],
  theme: {
    extend: {
      colors: {
        brand: {
          500: '#d61f26' // change to your red
        }
      }
    }
  },
  plugins: []
}
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {}
  }
}
@tailwind base;
@tailwind components;
@tailwind utilities;

html, body, #__next { height: 100%; }
import '../styles/globals.css'
import { CartProvider } from '../lib/cartContext'

export default function MyApp({ Component, pageProps }) {
  return (
    <CartProvider>
      <Component {...pageProps} />
    </CartProvider>
  )
}
import { createContext, useContext, useEffect, useState } from 'react'

const CartContext = createContext()
export function CartProvider({ children }) {
  const [cart, setCart] = useState(() => {
    try { return JSON.parse(localStorage.getItem('cart')||'[]') } catch { return [] }
  })
  useEffect(()=>{ localStorage.setItem('cart', JSON.stringify(cart)) }, [cart])
  const add = (product) => {
    setCart(prev => {
      const found = prev.find(p => p.id === product.id)
      if (found) return prev.map(p => p.id===product.id ? { ...p, qty: p.qty + (product.qty||1) } : p)
      return [...prev, { ...product, qty: product.qty || 1 }]
    })
  }
  const remove = (id) => setCart(prev => prev.filter(p=>p.id!==id))
  const clear = () => setCart([])
  return <CartContext.Provider value={{ cart, add, remove, clear }}>{children}</CartContext.Provider>
}
export const useCart = () => useContext(CartContext)
import Link from 'next/link'
import { useCart } from '../lib/cartContext'
import { useState } from 'react'

export default function Header(){
  const { cart } = useCart()
  const [open, setOpen] = useState(false)
  return (
    <header className="bg-white shadow">
      <div className="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between">
        <div className="flex items-center gap-6">
          <Link href="/"><a className="text-2xl font-bold text-black">GodzAprl.Co</a></Link>
          <nav className="hidden md:flex gap-4">
            <Link href="/products"><a className="px-3 py-2 rounded hover:bg-gray-100">Products</a></Link>
            <Link href="/vendors/create"><a className="px-3 py-2 rounded hover:bg-gray-100">Become a Vendor</a></Link>
          </nav>
        </div>

        <div className="flex items-center gap-4">
          <Link href="/search"><a className="hidden sm:inline px-3 py-2 rounded hover:bg-gray-100">Search</a></Link>
          <Link href="/cart"><a className="relative px-3 py-2">
            Cart
            <span className="ml-2 inline-flex items-center justify-center rounded-full bg-brand-500 px-2 py-1 text-xs text-white">{cart.length}</span>
          </a></Link>
          <button className="md:hidden" onClick={()=>setOpen(!open)}>Menu</button>
        </div>
      </div>
      {open && (
        <div className="md:hidden bg-white border-t">
          <div className="p-4">
            <Link href="/products"><a className="block py-2">Products</a></Link>
            <Link href="/vendors/create"><a className="block py-2">Become a Vendor</a></Link>
            <Link href="/login"><a className="block py-2">Sign In</a></Link>
          </div>
        </div>
      )}
    </header>
  )
}
import Link from 'next/link'
export default function ProductCard({ product }){
  return (
    <div className="border rounded overflow-hidden shadow-sm">
      <img src={product.image} className="w-full h-48 object-cover" alt={product.name} />
      <div className="p-4">
        <h3 className="font-semibold">{product.name}</h3>
        <p className="mt-2 text-gray-600">${product.price.toFixed(2)}</p>
        <div className="mt-4 flex gap-2">
          <Link href={`/product/${product.id}`}><a className="px-3 py-2 border rounded">View</a></Link>
        </div>
      </div>
    </div>
  )
}
import Head from 'next/head'
import Header from '../components/Header'
import ProductCard from '../components/ProductCard'
import Link from 'next/link'

export default function Home({ products }) {
  return (
    <>
      <Head><title>GodzAprl.Co — Home</title></Head>
      <Header />
      <main>
        <section className="bg-black text-white py-12">
          <div className="max-w-7xl mx-auto px-4 flex flex-col md:flex-row items-center gap-8">
            <div className="md:w-1/2">
              <h1 className="text-4xl font-extrabold">Shop the Hustle. Stay Motivated.</h1>
              <p className="mt-4 text-lg">Quality streetwear and gear. Fast shipping. Built for winners.</p>
              <Link href="/products"><a className="inline-block mt-6 bg-brand-500 px-6 py-3 rounded text-white">Shop Now</a></Link>
            </div>
            <div className="md:w-1/2">
              <img src="/assets/hero-placeholder.jpg" alt="hero" className="rounded shadow w-full" />
            </div>
          </div>
        </section>

        <section className="py-12">
          <div className="max-w-7xl mx-auto px-4">
            <h2 className="text-2xl font-bold mb-6">Featured products</h2>
            <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
              {products.map(p => <ProductCard key={p.id} product={p} />)}
            </div>
          </div>
        </section>
      </main>
      <footer className="bg-gray-100 py-8 mt-12">
        <div className="max-w-7xl mx-auto px-4 text-sm text-gray-700">© {new Date().getFullYear()} GodzAprl.Co — All rights reserved.</div>
      </footer>
    </>
  )
}

export async function getStaticProps(){
  const res = await fetch('http://localhost:3000/api/products').catch(()=>null)
  let products = []
  if (res && res.ok) products = await res.json()
  // fallback demo products
  if (!products || products.length===0) {
    products = [
      { id:'p1', name: 'Xtreme Hoodie', price:49.99, image:'/assets/p1.jpg', description:'Warm street hoodie' },
      { id:'p2', name: 'Grip Tee', price:24.99, image:'/assets/p2.jpg', description:'Lightweight tee' },
      { id:'p3', name: 'Snapback', price:19.99, image:'/assets/p3.jpg', description:'Adjustable cap' }
    ]
  }
  return { props: { products } }
}
import Header from '../../components/Header'
import ProductCard from '../../components/ProductCard'

export default function Products({ products }) {
  return (
    <>
      <Header />
      <div className="max-w-7xl mx-auto px-4 py-12">
        <h1 className="text-3xl font-bold mb-6">All Products</h1>
        <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
          {products.map(p => <ProductCard key={p.id} product={p} />)}
        </div>
      </div>
    </>
  )
}

export async function getStaticProps(){
  const res = await fetch('http://localhost:3000/api/products').catch(()=>null)
  const products = res && res.ok ? await res.json() : []
  return { props: { products } }
}
import Header from '../../components/Header'
import { useCart } from '../../lib/cartContext'

export default function ProductPage({ product }){
  const { add } = useCart()
  if (!product) return <div>Product not found</div>
  return (
    <>
      <Header />
      <div className="max-w-5xl mx-auto px-4 py-12">
        <div className="grid md:grid-cols-2 gap-8">
          <img src={product.image} className="w-full h-96 object-cover rounded" />
          <div>
            <h1 className="text-3xl font-bold">{product.name}</h1>
            <p className="mt-4 text-gray-700">{product.description}</p>
            <div className="mt-6">
              <span className="text-2xl font-semibold">${product.price.toFixed(2)}</span>
            </div>
            <div className="mt-6">
              <button onClick={()=>add(product)} className="bg-brand-500 text-white px-5 py-3 rounded">Add to cart</button>
            </div>
          </div>
        </div>
      </div>
    </>
  )
}

export async function getServerSideProps(context){
  const { id } = context.params
  const res = await fetch(`http://localhost:3000/api/products/${id}`).catch(()=>null)
  if (!res || !res.ok) {
    // fallback demo product
    return { props: { product: { id:'p1', name:'Xtreme Hoodie', price:49.99, image:'/assets/p1.jpg', description:'Warm street hoodie' } } }
  }
  const product = await res.json()
  return { props: { product } }
}
import Header from '../components/Header'
import { useCart } from '../lib/cartContext'

export default function Cart(){
  const { cart, remove, clear } = useCart()
  const total = cart.reduce((s,i)=>s+i.price*i.qty,0)
  return (
    <>
      <Header />
      <div className="max-w-4xl mx-auto px-4 py-12">
        <h1 className="text-2xl font-bold mb-6">Cart</h1>
        {cart.length===0 ? <p>Your cart is empty.</p> : (
          <>
            <ul>
              {cart.map(i=>(
                <li key={i.id} className="flex items-center gap-4 py-4 border-b">
                  <img src={i.image} className="w-24 h-24 object-cover rounded" />
                  <div className="flex-1">
                    <div className="font-semibold">{i.name}</div>
                    <div className="text-sm text-gray-600">Qty: {i.qty}</div>
                  </div>
                  <div className="text-right">
                    <div>${(i.price * i.qty).toFixed(2)}</div>
                    <button onClick={()=>remove(i.id)} className="text-sm text-red-600 mt-2">Remove</button>
                  </div>
                </li>
              ))}
            </ul>
            <div className="mt-6 flex justify-between items-center">
              <div>
                <button onClick={clear} className="text-sm">Clear cart</button>
              </div>
              <div className="text-right">
                <div className="text-lg">Total: ${total.toFixed(2)}</div>
                <button className="mt-2 bg-green-600 text-white px-4 py-2 rounded">Checkout (mock)</button>
              </div>
            </div>
          </>
        )}
      </div>
    </>
  )
}
export default function handler(req, res) {
  const products = [
    { id:'p1', name: 'Xtreme Hoodie', price:49.99, image:'/assets/p1.jpg', description:'Warm street hoodie' },
    { id:'p2', name: 'Grip Tee', price:24.99, image:'/assets/p2.jpg', description:'Lightweight tee' },
    { id:'p3', name: 'Snapback', price:19.99, image:'/assets/p3.jpg', description:'Adjustable cap' }
  ]
  res.status(200).json(products)
}
export default function handler(req, res) {
  const id = req.query.id
  const data = {
    p1: { id:'p1', name: 'GodzAprl Hoodie', price:49.99, image:'/assets/p1.jpg', description:'Warm street hoodie' },
    p2: { id:'p2', name: 'Grip Tee', price:24.99, image:'/assets/p2.jpg', description:'Lightweight tee' },
    p3: { id:'p3', name: 'Snapback', price:19.99, image:'/assets/p3.jpg', description:'Adjustable cap' }
  }
  if (data[id]) return res.status(200).json(data[id])
  return res.status(404).json({ message: 'Not found' })
}
