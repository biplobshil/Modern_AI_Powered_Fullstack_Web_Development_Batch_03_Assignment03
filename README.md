# 📊 বটিয়াঘাটার ভাটেল — অ্যাডমিন ড্যাশবোর্ড

খুলনার বটিয়াঘাটার সুগন্ধি **ভাটেল চাল**-এর অনলাইন ব্যবসার মালিকের জন্য অ্যাডমিন ড্যাশবোর্ড। মালিক পেজটা খুলে ৫ সেকেন্ডের মধ্যেই দেখতে পাবেন আজ কত বিক্রি হলো, কতগুলো অর্ডার এখনো পাঠানো বাকি আর কোন প্যাকেটের স্টক শেষ হয়ে আসছে।

**🔗 লাইভ সাইট:** https://biplobshil.github.io/Modern_AI_Powered_Fullstack_Web_Development_Batch_03_Assignment03/

> Modern AI Powered Fullstack Web Development (Batch 03) — Assignment 03: AI দিয়ে একটি সুন্দর অ্যাডমিন ড্যাশবোর্ড
> আগের মিশন: [ভাটেল চালের ল্যান্ডিং পেজ](https://biplobshil.github.io/Modern_AI_Powered_Fullstack_Web_Development_Batch_03_Assignment02/)

## যা যা আছে

- **Sidebar মেনু:** Dashboard, Orders, Products, Customers, Settings। প্রতিটি মেনু আলাদা পেজ খোলে।
- **Top bar:** সার্চ বক্স (অর্ডার, কাস্টমার বা জেলা দিয়ে খোঁজা যায়), নোটিফিকেশন ড্রপডাউন, অ্যাডমিনের ছবি ও নাম।
- **৫ সেকেন্ডের সারাংশ:** সবার উপরে এক লাইনে আজকের অবস্থা।
- **৪টা Stats কার্ড:** আজকের বিক্রি, আজকের অর্ডার, নতুন কাস্টমার, পেন্ডিং অর্ডার। প্রতিটির পাশে গতকালের সাথে তুলনা।
- **সাপ্তাহিক বিক্রির চার্ট:** এই সপ্তাহ বনাম গত সপ্তাহ। বারের ওপর মাউস রাখলে টাকার অঙ্ক দেখায়।
- **Recent Orders টেবিল:** Pending, Shipped, Delivered আর Cancelled স্ট্যাটাস আলাদা রঙের ব্যাজে।
- **Top Products** আর **Low Stock** লিস্ট।
- **Orders পেজে স্ট্যাটাস ফিল্টার।**
- 📱 মোবাইলে Sidebar লুকানো থাকে, ☰ বাটনে চাপ দিলে খোলে।
- 🌙 **Dark Mode** (বোনাস)। একবার বেছে নিলে পরেরবার খুললেও সেটাই থাকে।

## ডেটা

সব ডেটা ডামি, কিন্তু বাস্তবের মতো করে সাজানো। ল্যান্ডিং পেজের প্যাকেজ আর দাম (৫ কেজি ৳৭৫০, ১০ কেজি ৳১,৪৫০, ২৫ কেজি ৳৩,৫০০) আর ডেলিভারি চার্জ (খুলনায় ৳৬০, বাইরে ৳১২০, ২৫ কেজিতে ফ্রি) মিলিয়ে প্রতিটি অর্ডারের মোট টাকা হিসাব করা হয়েছে। ডেটা আছে `index.html`-এর `<script>` অংশে, `ORDERS`, `PRODUCTS` আর `WEEK` নামে।

## টেকনোলজি

HTML5 · CSS3 (Grid, Flexbox, CSS Variables) · Vanilla JavaScript · SVG চার্ট (কোনো লাইব্রেরি নেই) · Google Fonts (Hind Siliguri) · GitHub Pages

## লোকালি চালানো

```bash
git clone https://github.com/biplobshil/REPO_NAME.git
cd REPO_NAME
open index.html
```
