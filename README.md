# newallinone<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>JKS Group All-in-One Platform</title>
<style>
  body {
    background: #20242b;
    color: #fff;
    font-family: 'Segoe UI', Arial, sans-serif;
    margin: 0; padding: 0;
  }
  header {
    text-align: center;
    margin-top: 32px;
  }
  .main-title {
    font-size: 2.4em;
    color: #0fccfc;
    font-weight: 700;
    margin-bottom: 40px;
    letter-spacing: 2px;
    text-shadow: 0 0 16px #089dccaa;
  }
  .dashboard, .view-section {
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .folders-wrap, .service-list, .events-categories, .category-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 2rem;
  }
  .folder-card, .service-card, .category-card, .event-card {
    background: #22263a;
    color: #ffe27f;
    border: 2.5px solid #ffe27f;
    font-weight: 700;
    font-size: 1.15em;
    border-radius: 10px;
    padding: 30px 45px;
    cursor: pointer;
    user-select: none;
    text-align: center;
    box-shadow: 0 0 18px 3px #ffe27f88, 0 5px 18px #101217;
    transition: background-color 0.36s ease, color 0.36s ease, transform 0.16s ease;
  }
  .folder-card:hover, .service-card:hover, .category-card:hover, .event-card:hover {
    background-color: #ffe27f;
    color: #202733;
    border-color: #0fccfc;
    box-shadow: 0 0 20px 7px #0fccfccc, 0 6px 28px #21262e;
    transform: scale(1.09);
  }
  .section-title {
    color: #ffe27f;
    font-size: 1.6em;
    font-weight: 700;
    margin-top: 10px;
    margin-bottom: 25px;
    letter-spacing: 1.3px;
    text-shadow: 0 0 14px #ffe27fbb;
  }
  .back-btn {
    margin: 34px auto 0;
    background: #ffe27f;
    color: #1f2633;
    border: 2.5px solid #ffe27f;
    font-weight: 800;
    font-size: 18px;
    padding: 15px 65px;
    border-radius: 14px;
    box-shadow: 2px 2px 14px #03a9f455;
    cursor: pointer;
    transition: background-color 0.28s ease, color 0.28s ease;
    user-select: none;
    display: block;
  }
  .back-btn:hover {
    background: #0fccfc;
    color: white;
    border-color: #0fccfc;
    box-shadow: 0 0 30px #0fccfcbb;
  }
  /* Contact Form Styles */
  form.contact-form {
    max-width: 480px;
    background: #182440;
    margin: 3rem auto 4rem auto;
    color: #b4d0f7;
    border-radius: 12px;
    border: 2px solid #1767a1;
    padding: 2rem 2.8rem;
    font-size: 1em;
  }
  form.contact-form label {
    font-weight: 700;
    margin-bottom: 10px;
    display: block;
  }
  form.contact-form input, form.contact-form textarea {
    width: 100%;
    background-color: #0f1d36;
    border: none;
    padding: 12px 14px;
    margin-bottom: 24px;
    color: #cae3ff;
    font-size: 16px;
    border-radius: 9px;
    box-sizing: border-box;
    resize: vertical;
    border: 1.5px solid #4a8ed8;
  }
  form.contact-form input:focus, form.contact-form textarea:focus {
    background-color: #134e8b;
    border-color: #94d5ff;
    outline: none;
  }
  form.contact-form button {
    background-color: #12beff;
    border: none;
    border-radius: 12px;
    padding: 16px 0;
    font-weight: 900;
    font-size: 1.2em;
    color: #0a283c;
    cursor: pointer;
    transition: background-color 0.3s ease;
    width: 100%;
  }
  form.contact-form button:hover {
    background-color: #2ee0ff;
  }
  /* Responsive tweaks */
  @media (max-width: 900px) {
    .folders-wrap, .service-list, .events-categories, .category-list {
      flex-direction: column;
      gap: 2rem;
      align-items: center;
    }
    .folder-card, .service-card, .category-card, .event-card {
      width: 90%;
      padding: 24px 16px;
      font-size: 1.05em;
    }
  }
</style>
</head>
<body>
<header><div class="main-title">JKS Group of Business</div></header>
<main>
  <section id="dashboard" class="dashboard">
    <div class="folders-wrap">
      <div class="folder-card" onclick="openModule('ecommerce')">My E-commerce</div>
      <div class="folder-card" onclick="openModule('events')">Events & Catering</div>
      <div class="folder-card" onclick="openModule('courier')">Courier & Ride Booking</div>
      <div class="folder-card" onclick="openModule('job')">Job Consultancy & Services</div>
      <div class="folder-card" onclick="openModule('tours')">Tours & Travels</div>
      <div class="folder-card" onclick="openModule('realestate')">Real Estate & Construction</div>
      <div class="folder-card" onclick="openModule('investment')">Investment & Business</div>
      <div class="folder-card" onclick="openModule('loans')">Loans & Insurance</div>
      <div class="folder-card" onclick="openModule('home')">Home Services</div>
    </div>
  </section>
  <!-- Service View -->
  <section id="serviceView" class="view-section" style="display:none;">
    <div class="section-title" id="serviceTitle"></div>
    <div class="service-list" id="serviceList"></div>
    <button class="back-btn" onclick="backToDashboard()">Back to Dashboard</button>
  </section>
  <!-- Events & Catering -->
  <section id="eventsView" class="view-section" style="display:none;">
    <div class="section-title" id="eventsCategoryTitle"></div>
    <div class="events-categories" id="eventsCategories"></div>
    <div class="service-list" id="eventsServiceList"></div>
    <form class="contact-form" id="eventContactForm" style="display:none;">
      <h3 id="eventsContactTitle"></h3>
      <label>Name:</label><input id="eventsUserName" type="text" required />
      <label>Mobile Number:</label><input id="eventsUserPhone" type="tel" pattern="[6-9][0-9]{9}" maxlength="10" required />
      <label>Message:</label><textarea id="eventsUserMessage" rows="4" required></textarea>
      <button type="button" onclick="submitEventsForm()">Submit via WhatsApp</button>
      <button type="button" class="back-btn" onclick="backToEventsCategory()">Back to Category</button>
    </form>
    <button class="back-btn" onclick="backToDashboard()">Back to Dashboard</button>
  </section>
  <!-- E-commerce -->
  <section id="ecomView" class="view-section" style="display:none;">
    <div class="section-title" id="ecomTitle">My E-commerce</div>
    <div class="service-list category-list">
      <div class="category-card" onclick="showOrderForm('Groceries')">Groceries</div>
      <div class="category-card" onclick="showOrderForm('Food')">Food</div>
      <div class="category-card" onclick="showOrderForm('Pharmacy')">Pharmacy</div>
    </div>
    <div id="ecomFormSlot"></div>
    <button class="back-btn" onclick="backToDashboard()">Back to Dashboard</button>
  </section>
  <!-- More modules can be added in similar sections -->
</main>
<script>
const modules = {
  ecommerce: [],
  courier: ['Courier Booking', 'Ride Booking', 'Tracking', 'Support'],
  job: ['Job Search', 'Post Resume', 'Local', 'Non-Local', 'PG', 'Services'],
  tours: ['Tour Bookings', 'Custom Tours', 'Homestay', 'Tickets'],
  realestate: ['Buy', 'Sell', 'Tolet', 'Key', 'Construction', 'Industry'],
  investment: ['Gold', 'Silver', 'Real Estate', 'Business'],
  loans: ['Loan', 'Car', 'Bike', 'House', 'Personal', 'Business', 'Health Insurance', 'Mobile Insurance'],
  home: ['CC Camera Installation', 'Computer Repair', 'Car Wash', 'Mobile Repair', 'Electrician', 'Cleaning', 'Driver', 'Painter', 'Plumber', 'Cook Service']
};
const eventsCategories = {
  package: [
    {name: "Silver (50k -160k)", services: ["Decoration", "Catering", "DJ & Music", "Guest House", "Chocolate & Cake", "Games & Entertainment"]},
    {name: "Gold (150k - 300k)", services: ["Decoration", "Catering", "Photography", "Anchor & Actors", "Vehicles"]},
    {name: "Diamond (500k - 5M)", services: ["Premium Decoration", "Luxury Catering", "Video & Photography", "Celebrity Anchors"]},
    {name: "Platinum (500k - 800k)", services: ["Special Decoration", "Exclusive Catering", "Top DJs", "Private Guest House"]}
  ],
  customized: ["Decoration", "Catering", "Photography & Videography", "Anchor & Actors", "DJ & Singers", "Guest House", "Chocolate & Cake", "Games & Entertainment", "Jewellery", "Invitation Cards", "Vehicles", "Return Gifts", "Makeup Artist", "Mehandi Artist", "Clothing & Accessories"],
  premium: ["Decoration", "Catering", "Photography & Videography", "Anchor & Actors", "DJ & Singers", "Guest House", "Chocolate & Cake", "Games & Entertainment", "Jewellery", "Invitation Cards", "Vehicles", "Return Gifts", "Makeup Artist", "Mehandi Artist", "Clothing & Accessories"]
};

function openModule(module) {
  // hide all views
  document.getElementById('dashboard').style.display = 'none';
  document.getElementById('serviceView').style.display = 'none';
  document.getElementById('eventsView').style.display = 'none';
  document.getElementById('ecomView').style.display = 'none';

  if(module === 'events'){
    openEventsDashboard();
    return;
  }
  if(module === 'ecommerce') {
    document.getElementById('ecomView').style.display = 'flex';
    return;
  }
  const serviceList = document.getElementById('serviceList');
  serviceList.innerHTML = '';
  modules[module].forEach(service => {
    const serviceDiv = document.createElement('div');
    serviceDiv.className = 'service-card';
    serviceDiv.textContent = service;
    serviceList.appendChild(serviceDiv);
  });
  document.getElementById('serviceTitle').textContent = module.charAt(0).toUpperCase() + module.slice(1);
  document.getElementById('serviceView').style.display = 'flex';
}
function backToDashboard() {
  document.getElementById('dashboard').style.display = 'flex';
  document.getElementById('serviceView').style.display = 'none';
  document.getElementById('eventsView').style.display = 'none';
  document.getElementById('ecomView').style.display = 'none';
}

// EVENTS & CATERING

let currentEventCategory = '';
let currentEventService = '';

function openEventsDashboard() {
  document.getElementById('eventsView').style.display = 'flex';
  document.getElementById('eventsCategoryTitle').textContent = 'Events & Catering Categories';
  let catsHTML='';
  for (let cat in eventsCategories){
    catsHTML+=`<div class="category-card" onclick="openEventsCategory('${cat}')">${cat.charAt(0).toUpperCase() + cat.slice(1)}</div>`;
  }
  document.getElementById('eventsCategories').innerHTML = catsHTML;
  document.getElementById('eventsServiceList').innerHTML = '';
  document.getElementById('eventContactForm').style.display = 'none';
}
function openEventsCategory(cat){
  currentEventCategory = cat;
  currentEventService = '';
  document.getElementById('eventsServiceList').style.display='flex';
  document.getElementById('eventContactForm').style.display='none';
  document.getElementById('eventsCategoryTitle').innerText = cat.charAt(0).toUpperCase() + cat.slice(1) + ' Services';
  const list = document.getElementById('eventsServiceList');
  list.innerHTML = '';
  if (cat === 'package'){
    eventsCategories.package.forEach(pkg => {
      let d = document.createElement('div');
      d.className = 'service-card';
      d.style.width = '280px';
      d.textContent = pkg.name;
      d.onclick = () => openEventService(pkg.name, pkg.services);
      list.appendChild(d);
    });
  } else {
    eventsCategories[cat].forEach(svc => {
      let d = document.createElement('div');
      d.className = 'service-card';
      d.style.width = '200px';
      d.textContent = svc;
      d.onclick = () => openEventContactForm(svc, cat);
      list.appendChild(d);
    });
  }
}
function openEventService(pkgName, services){
  currentEventService = '';
  document.getElementById('eventsCategoryTitle').innerText = `${pkgName} Package Services`;
  const list = document.getElementById('eventsServiceList');
  list.innerHTML = '';
  services.forEach(svc => {
    let d = document.createElement('div');
    d.className = 'category-card';
    d.style.width = '220px';
    d.textContent = svc;
    d.onclick = () => openEventContactForm(svc, pkgName);
    list.appendChild(d);
  });
}
function openEventContactForm(serviceName, category) {
  currentEventService = serviceName;
  document.getElementById('eventsServiceList').style.display = 'none';
  document.getElementById('eventContactForm').style.display = 'block';
  document.getElementById('eventsContactTitle').innerText = `Contact for ${serviceName}`;
  document.getElementById('eventsUserName').value = '';
  document.getElementById('eventsUserPhone').value = '';
  document.getElementById('eventsUserMessage').value = '';
  document.getElementById('eventsUserName').setAttribute('data-cat', category);
  document.getElementById('eventsUserName').setAttribute('data-serv', serviceName);
}
function submitEventsForm(){
  const name = document.getElementById('eventsUserName').value.trim();
  const phone = document.getElementById('eventsUserPhone').value.trim();
  const msg = document.getElementById('eventsUserMessage').value.trim();
  const cat = document.getElementById('eventsUserName').getAttribute('data-cat') || '';
  const serv = document.getElementById('eventsUserName').getAttribute('data-serv') || '';
  if(!name || !phone || !msg){
    alert('Please fill all details!');
    return;
  }
  const wNumber='8977143043';
  const fullMessage = `Name: ${encodeURIComponent(name)}%0APhone: ${encodeURIComponent(phone)}%0AService: ${encodeURIComponent(serv)}%0ACategory: ${encodeURIComponent(cat)}%0AMessage: ${encodeURIComponent(msg)}`;
  window.open(`https://wa.me/${wNumber}?text=${fullMessage}`, '_blank');
}
function backToEventsCategory(){
  document.getElementById('eventContactForm').style.display = 'none';
  document.getElementById('eventsServiceList').style.display = 'flex';
}

// E-Commerce ordering
function showOrderForm(cat){
  const container=document.getElementById('ecomFormSlot');
  container.innerHTML=`
    <form class="contact-form" onsubmit="submitOrderForm(event, '${cat}')">
      <h3 style="color:#ffe27f;">Order via WhatsApp: ${cat}</h3>
      <label>Name:</label>
      <input type="text" name="name" required/>
      <label>Phone:</label>
      <input type="tel" name="phone" maxlength="10" pattern="[6-9][0-9]{9}" required/>
      <label>Order Details:</label>
      <textarea name="orderDetails" required></textarea>
      <label>Delivery Address:</label>
      <textarea name="deliveryAddress" required></textarea>
      <button type="submit">Place Order via WhatsApp</button>
    </form>
  `;
}
function submitOrderForm(e, cat){
  e.preventDefault();
  const form = e.target;
  const name = form.name.value.trim();
  const phone = form.phone.value.trim();
  const orderDetails = form.orderDetails.value.trim();
  const address = form.deliveryAddress.value.trim();
  if(!name || !phone || !orderDetails || !address){
    alert('All fields are required.');
    return;
  }
  const wNumber='8977143043';
  const msg = `Order from JKS E-commerce:%0ACategory: ${cat}%0AName: ${name}%0APhone: ${phone}%0AOrder: ${orderDetails}%0AAddress: ${address}`;
  window.open(`https://wa.me/${wNumber}?text=${msg}`, '_blank');
}

// Navigation for ecom page
function backToDashboard(){
  document.getElementById('dashboard').style.display = 'flex';
  document.getElementById('serviceView').style.display = 'none';
  document.getElementById('eventsView').style.display = 'none';
  document.getElementById('ecomView').style.display = 'none';
  document.getElementById('ecomFormSlot').innerHTML = '';
}
</script>
</body>
</html>
