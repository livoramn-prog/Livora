<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Livora Brand</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        * { font-family: system-ui, -apple-system, sans-serif; }
        .hidden { display: none; }
        .modal { position: fixed; inset: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 50; }
    </style>
</head>
<body class="bg-gray-50">

<!-- HOME PAGE -->
<div id="homePage">
    <!-- Header -->
    <div class="bg-blue-600 text-white p-4 sticky top-0 z-10 shadow-lg">
        <div class="max-w-4xl mx-auto flex justify-between items-center">
            <h1 class="text-2xl font-bold">ShopMN</h1>
            <button onclick="showAdminLogin()" class="text-sm opacity-75 hover:opacity-100">Админ</button>
        </div>
    </div>

    <!-- Hero -->
    <div class="bg-gradient-to-r from-blue-600 to-blue-800 text-white p-8 text-center">
        <h2 class="text-3xl font-bold mb-2">Монголд хамгийн хурдан хүргэлт</h2>
        <p class="text-lg mb-4">Өнөөдөр захиалаад маргааш авна</p>
        <div class="flex justify-center gap-2 text-sm">
            <span>🔥 Өнөөдөр <span id="todayOrders">247</span> хүн захиалсан</span>
        </div>
    </div>

    <!-- Trust Badges -->
    <div class="max-w-4xl mx-auto grid grid-cols-2 md:grid-cols-4 gap-4 p-4 -mt-6">
        <div class="bg-white p-3 rounded-lg shadow text-center text-sm font-medium">✅ QR төлбөр</div>
        <div class="bg-white p-3 rounded-lg shadow text-center text-sm font-medium">🚚 Үнэгүй хүргэлт</div>
        <div class="bg-white p-3 rounded-lg shadow text-center text-sm font-medium">⭐ 5000+ хэрэглэгч</div>
        <div class="bg-white p-3 rounded-lg shadow text-center text-sm font-medium">🔒 Найдвартай</div>
    </div>

    <!-- Products -->
    <div class="max-w-4xl mx-auto p-4">
        <h3 class="text-2xl font-bold mb-4">📦 Бараа</h3>
        <div id="productsList" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </div>
</div>

<!-- ORDER PAGE -->
<div id="orderPage" class="hidden">
    <div class="bg-blue-600 text-white p-4 flex items-center gap-3">
        <button onclick="showHome()" class="text-2xl">←</button>
        <h2 class="text-xl font-bold">Таны захиалга</h2>
    </div>

    <div class="max-w-2xl mx-auto p-4">
        <div class="bg-white rounded-lg shadow-lg p-4 mb-4">
            <h3 class="font-bold text-lg mb-3">📦 Сонгосон бараа:</h3>
            <div id="cartItems"></div>

            <div class="bg-blue-50 p-4 rounded-lg mt-4">
                <div class="flex justify-between mb-2">
                    <span>Нийт дүн:</span>
                    <span class="font-bold"><span id="totalAmount">0</span>₮</span>
                </div>
                <div class="flex justify-between mb-2">
                    <span>Хүргэлт:</span>
                    <span class="font-bold text-green-600">ҮНЭГҮЙ</span>
                </div>
                <div class="border-t pt-2 flex justify-between text-xl">
                    <span class="font-bold">ТӨЛӨХ ДҮН:</span>
                    <span class="font-bold text-blue-600"><span id="totalAmount2">0</span>₮</span>
                </div>
            </div>
        </div>

        <div class="bg-white rounded-lg shadow-lg p-4">
            <h3 class="font-bold text-lg mb-3">📝 Таны мэдээлэл:</h3>
            <input type="text" id="customerName" placeholder="Нэр" class="w-full p-3 border rounded-lg mb-3 text-lg">
            <input type="tel" id="customerPhone" placeholder="Утасны дугаар (8 орон)" maxlength="8" class="w-full p-3 border rounded-lg mb-3 text-lg">
            <textarea id="customerAddress" placeholder="Хүргэлтийн хаяг" class="w-full p-3 border rounded-lg mb-4 text-lg h-24"></textarea>
            
            <div class="flex items-center gap-2 mb-4 text-sm">
                <input type="checkbox" checked disabled class="w-4 h-4">
                <span>QPay-аар төлнө</span>
            </div>

            <button onclick="submitOrder()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-4 rounded-lg text-lg transition">
                🔵 Захиалга батлах
            </button>
        </div>
    </div>
</div>

<!-- PAYMENT PAGE -->
<div id="paymentPage" class="hidden min-h-screen flex items-center justify-center p-4">
    <div class="bg-white rounded-lg shadow-lg p-6 max-w-md w-full text-center">
        <h2 class="text-2xl font-bold mb-4">💳 Төлбөр төлөх</h2>
        <div class="text-3xl font-bold text-blue-600 mb-6">
            <span id="paymentAmount">0</span>₮
        </div>
        
        <div class="bg-gray-100 p-8 rounded-lg mb-4">
            <div class="text-6xl mb-2">📱</div>
            <div class="text-xs text-gray-600 font-mono" id="qrCode"></div>
        </div>

        <p class="text-sm text-gray-600 mb-6">
            QPay, Most Money, Хаан Банк, Голомт Банк аппликейшнээр дээрх QR кодыг уншуулж төлнө үү
        </p>

        <div class="text-sm text-orange-600 mb-4">⏱ Хүлээгдэж байна...</div>

        <button onclick="confirmPayment()" class="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-3 rounded-lg transition">
            ✅ Төлбөр төлсөн
        </button>
    </div>
</div>

<!-- SUCCESS PAGE -->
<div id="successPage" class="hidden min-h-screen flex items-center justify-center p-4">
    <div class="bg-white rounded-lg shadow-lg p-8 max-w-md w-full text-center">
        <div class="text-6xl mb-4">✅</div>
        <h2 class="text-2xl font-bold mb-4">Захиалга амжилттай!</h2>
        
        <div class="bg-blue-50 p-4 rounded-lg mb-6 text-left">
            <div class="mb-2"><strong>Захиалгын дугаар:</strong> <span id="successOrderNumber"></span></div>
            <div class="mb-2"><strong>Төлбөрийн дүн:</strong> <span id="successAmount"></span>₮</div>
            <div><strong>Хүргэх хаяг:</strong> <span id="successAddress"></span></div>
        </div>

        <p class="text-gray-600 mb-6">
            📞 Бид танд 10 минутын дотор холбогдох болно
        </p>

        <button onclick="resetAndGoHome()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-lg transition">
            🏠 Нүүр хуудас руу буцах
        </button>
    </div>
</div>

<!-- ADMIN LOGIN -->
<div id="adminLoginPage" class="hidden min-h-screen flex items-center justify-center p-4">
    <div class="bg-white rounded-lg shadow-lg p-8 max-w-md w-full">
        <h2 class="text-2xl font-bold mb-6 text-center">🔐 Админ нэвтрэх</h2>
        <input type="password" id="adminPassword" placeholder="Нууц үг" class="w-full p-3 border rounded-lg mb-4">
        <button onclick="adminLogin()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-lg mb-2">
            Нэвтрэх
        </button>
        <button onclick="showHome()" class="w-full bg-gray-200 hover:bg-gray-300 text-gray-800 font-bold py-3 rounded-lg">
            Буцах
        </button>
        <p class="text-xs text-gray-500 text-center mt-4">Нууц үг: admin123</p>
    </div>
</div>

<!-- ADMIN DASHBOARD -->
<div id="adminPage" class="hidden">
    <div class="bg-blue-600 text-white p-4">
        <div class="max-w-6xl mx-auto flex justify-between items-center">
            <h1 class="text-2xl font-bold">📊 Админ Dashboard</h1>
            <button onclick="showHome()" class="bg-blue-700 px-4 py-2 rounded">Гарах</button>
        </div>
    </div>

    <div class="max-w-6xl mx-auto p-4">
        <!-- Stats -->
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-6">
            <div class="bg-white p-4 rounded-lg shadow">
                <div class="text-gray-600 text-sm">Нийт захиалга</div>
                <div class="text-2xl font-bold" id="totalOrdersCount">0</div>
            </div>
            <div class="bg-white p-4 rounded-lg shadow">
                <div class="text-gray-600 text-sm">Pending</div>
                <div class="text-2xl font-bold text-orange-600" id="pendingCount">0</div>
            </div>
            <div class="bg-white p-4 rounded-lg shadow">
                <div class="text-gray-600 text-sm">Төлбөр төлсөн</div>
                <div class="text-2xl font-bold text-green-600" id="paidCount">0</div>
            </div>
            <div class="bg-white p-4 rounded-lg shadow">
                <div class="text-gray-600 text-sm">Нийт борлуулалт</div>
                <div class="text-xl font-bold" id="totalSales">0₮</div>
            </div>
        </div>

        <!-- Tabs -->
        <div class="bg-white rounded-lg shadow mb-4">
            <div class="flex border-b">
                <button onclick="showAdminOrders()" id="ordersTab" class="px-6 py-3 font-medium border-b-2 border-blue-600 text-blue-600">
                    Захиалга
                </button>
                <button onclick="showAdminProducts()" id="productsTab" class="px-6 py-3 font-medium text-gray-600">
                    Бараа
                </button>
            </div>
        </div>

        <!-- Orders List -->
        <div id="adminOrdersList" class="bg-white rounded-lg shadow">
            <div class="p-4 border-b">
                <h3 class="font-bold text-lg">📋 Захиалгууд</h3>
            </div>
            <div id="ordersContent" class="divide-y max-h-96 overflow-y-auto"></div>
        </div>

        <!-- Products List -->
        <div id="adminProductsList" class="hidden">
            <button onclick="showProductForm()" class="mb-4 bg-green-600 hover:bg-green-700 text-white font-bold px-6 py-3 rounded-lg">
                + Бараа нэмэх
            </button>
            <div id="productsContent" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
        </div>
    </div>
</div>

<!-- Product Form Modal -->
<div id="productModal" class="modal hidden">
    <div class="bg-white rounded-lg shadow-xl p-6 max-w-md w-full max-h-[90vh] overflow-y-auto">
        <div class="flex justify-between items-center mb-4">
            <h3 class="text-xl font-bold" id="modalTitle">Бараа нэмэх</h3>
            <button onclick="closeProductModal()" class="text-2xl">&times;</button>
        </div>
        
        <input type="hidden" id="editProductId">
        <input type="text" id="productName" placeholder="Барааны нэр" class="w-full p-3 border rounded-lg mb-3">
        <input type="number" id="productPrice" placeholder="Үнэ" class="w-full p-3 border rounded-lg mb-3">
        <textarea id="productDescription" placeholder="Тайлбар" class="w-full p-3 border rounded-lg mb-3 h-20"></textarea>
        <input type="text" id="productImage" placeholder="Зургийн URL" class="w-full p-3 border rounded-lg mb-3">
        <input type="number" id="productStock" placeholder="Stock тоо" class="w-full p-3 border rounded-lg mb-4">
        
        <div class="flex gap-2">
            <button onclick="saveProduct()" class="flex-1 bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-lg">
                Хадгалах
            </button>
            <button onclick="closeProductModal()" class="flex-1 bg-gray-200 hover:bg-gray-300 text-gray-800 font-bold py-3 rounded-lg">
                Болих
            </button>
        </div>
    </div>
</div>

<script>
// Data Storage
let products = [
    {
        id: 1,
        name: 'Premium Цамц',
        price: 89000,
        description: 'Өндөр чанартай, тав тухтай цамц',
        image: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=400&h=400&fit=crop',
        stock: 12
    },
    {
        id: 2,
        name: 'Спорт Пүүз',
        price: 120000,
        description: 'Гүйлт хийхэд тохиромжтой',
        image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400&h=400&fit=crop',
        stock: 8
    },
    {
        id: 3,
        name: 'Өвлийн Куртка',
        price: 250000,
        description: 'Дулаахан, загварлаг куртка',
        image: 'https://images.unsplash.com/photo-1551028719-00167b16eac5?w=400&h=400&fit=crop',
        stock: 5
    }
];

let cart = [];
let orders = [];
let currentOrder = null;

// Load data from localStorage
function loadData() {
    const savedProducts = localStorage.getItem('products');
    const savedOrders = localStorage.getItem('orders');
    
    if (savedProducts) products = JSON.parse(savedProducts);
    if (savedOrders) orders = JSON.parse(savedOrders);
}

function saveData() {
    localStorage.setItem('products', JSON.stringify(products));
    localStorage.setItem('orders', JSON.stringify(orders));
}

// Initialize
loadData();
renderProducts();

// Navigation
function showHome() {
    hideAll();
    document.getElementById('homePage').classList.remove('hidden');
}

function showOrder() {
    hideAll();
    document.getElementById('orderPage').classList.remove('hidden');
    renderCart();
}

function showPayment() {
    hideAll();
    document.getElementById('paymentPage').classList.remove('hidden');
}

function showSuccess() {
    hideAll();
    document.getElementById('successPage').classList.remove('hidden');
}

function showAdminLogin() {
    hideAll();
    document.getElementById('adminLoginPage').classList.remove('hidden');
}

function showAdmin() {
    hideAll();
    document.getElementById('adminPage').classList.remove('hidden');
    showAdminOrders();
    updateAdminStats();
}

function hideAll() {
    document.querySelectorAll('body > div').forEach(div => div.classList.add('hidden'));
}

// Products
function renderProducts() {
    const container = document.getElementById('productsList');
    container.innerHTML = products.map(p => `
        <div class="bg-white rounded-lg shadow-lg overflow-hidden hover:shadow-xl transition">
            <img src="${p.image}" alt="${p.name}" class="w-full h-48 object-cover">
            <div class="p-4">
                <h4 class="font-bold text-lg mb-1">${p.name}</h4>
                <p class="text-gray-600 text-sm mb-2">${p.description}</p>
                <div class="flex justify-between items-center mb-3">
                    <span class="text-2xl font-bold text-blue-600">${p.price.toLocaleString()}₮</span>
                    <span class="text-xs text-orange-600 font-medium">${p.stock} ширхэг үлдсэн</span>
                </div>
                <button onclick="addToCart(${p.id})" class="w-full bg-orange-500 hover:bg-orange-600 text-white font-bold py-3 rounded-lg transition">
                    Захиалах
                </button>
            </div>
        </div>
    `).join('');
}

function addToCart(productId) {
    const product = products.find(p => p.id === productId);
    const existing = cart.find(item => item.id === productId);
    
    if (existing) {
        existing.quantity++;
    } else {
        cart.push({ ...product, quantity: 1 });
    }
    
    showOrder();
}

function renderCart() {
    const container = document.getElementById('cartItems');
    const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
    
    container.innerHTML = cart.map(item => `
        <div class="flex gap-3 mb-3 pb-3 border-b">
            <img src="${item.image}" alt="${item.name}" class="w-20 h-20 object-cover rounded">
            <div class="flex-1">
                <h4 class="font-bold">${item.name}</h4>
                <div class="flex items-center gap-2 mt-1">
                    <button onclick="updateQuantity(${item.id}, -1)" class="bg-gray-200 p-1 rounded">−</button>
                    <span class="font-bold">${item.quantity}</span>
                    <button onclick="updateQuantity(${item.id}, 1)" class="bg-gray-200 p-1 rounded">+</button>
                    <button onclick="removeFromCart(${item.id})" class="ml-auto text-red-500">🗑️</button>
                </div>
            </div>
            <div class="text-right">
                <span class="font-bold">${(item.price * item.quantity).toLocaleString()}₮</span>
            </div>
        </div>
    `).join('');
    
    document.getElementById('totalAmount').textContent = total.toLocaleString();
    document.getElementById('totalAmount2').textContent = total.toLocaleString();
}

function updateQuantity(productId, change) {
    const item = cart.find(i => i.id === productId);
    if (item) {
        item.quantity = Math.max(1, item.quantity + change);
        renderCart();
    }
}

function removeFromCart(productId) {
    cart = cart.filter(i => i.id !== productId);
    renderCart();
}

// Order
function submitOrder() {
    const name = document.getElementById('customerName').value.trim();
    const phone = document.getElementById('customerPhone').value.trim();
    const address = document.getElementById('customerAddress').value.trim();
    
    if (!name || !phone || !address) {
        alert('❌ Бүх талбарыг бөглөнө үү');
        return;
    }
    
    if (phone.length !== 8) {
        alert('❌ Утасны дугаар 8 оронтой байх ёстой');
        return;
    }
    
    const orderNumber = `#${String(orders.length + 1).padStart(5, '0')}`;
    const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
    
    currentOrder = {
        orderNumber,
        customer: { name, phone, address },
        items: [...cart],
        total,
        status: 'Pending',
        date: new Date().toISOString()
    };
    
    orders.push(currentOrder);
    saveData();
    
    document.getElementById('paymentAmount').textContent = total.toLocaleString();
    document.getElementById('qrCode').textContent = `QPAY:${orderNumber}:${total}`;
    
    const todayCount = parseInt(document.getElementById('todayOrders').textContent);
    document.getElementById('todayOrders').textContent = todayCount + 1;
    
    showPayment();
}

function confirmPayment() {
    currentOrder.status = 'Paid';
    saveData();
    
    document.getElementById('successOrderNumber').textContent = currentOrder.orderNumber;
    document.getElementById('successAmount').textContent = currentOrder.total.toLocaleString();
    document.getElementById('successAddress').textContent = currentOrder.customer.address;
    
    showSuccess();
}

function resetAndGoHome() {
    cart = [];
    currentOrder = null;
    document.getElementById('customerName').value = '';
    document.getElementById('customerPhone').value = '';
    document.getElementById('customerAddress').value = '';
    showHome();
}

// Admin
function adminLogin() {
    const password = document.getElementById('adminPassword').value;
    if (password === 'admin123') {
        showAdmin();
    } else {
        alert('❌ Нууц үг буруу байна');
    }
}

function updateAdminStats() {
    const pending = orders.filter(o => o.status === 'Pending').length;
    const paid = orders.filter(o => o.status === 'Paid').length;
    const totalSales = orders.filter(o => o.status === 'Paid').reduce((sum, o) => sum + o.total, 0);
    
    document.getElementById('totalOrdersCount').textContent = orders.length;
    document.getElementById('pendingCount').textContent = pending;
    document.getElementById('paidCount').textContent = paid;
    document.getElementById('totalSales').textContent = totalSales.toLocaleString() + '₮';
}

function showAdminOrders() {
    document.getElementById('ordersTab').className = 'px-6 py-3 font-medium border-b-2 border-blue-600 text-blue-600';
    document.getElementById('productsTab').className = 'px-6 py-3 font-medium text-gray-600';
    document.getElementById('adminOrdersList').classList.remove('hidden');
    document.getElementById('adminProductsList').classList.add('hidden');
    renderAdminOrders();
}

function showAdminProducts() {
    document.getElementById('productsTab').className = 'px-6 py-3 font-medium border-b-2 border-blue-600 text-blue-600';
    document.getElementById('ordersTab').className = 'px-6 py-3 font-medium text-gray-600';
    document.getElementById('adminProductsList').classList.remove('hidden');
    document.getElementById('adminOrdersList').classList.add('hidden');
    renderAdminProducts();
}

function renderAdminOrders() {
    const container = document.getElementById('ordersContent');
    container.innerHTML = orders.slice().reverse().map(order => `
        <div class="p-4 hover:bg-gray-50">
            <div class="flex justify-between items-start mb-2">
                <div>
                    <div class="font-bold">${order.orderNumber}</div>
                    <div class="text-sm text-gray-600">${order.customer.name} - ${order.customer.phone}</div>
                    <div class="text-sm text-gray-600">${order.customer.address}</div>
                </div>
                <div class="text-right">
                    <div class="font-bold">${order.total.toLocaleString()}₮</div>
                    <select onchange="updateOrderStatus('${order.orderNumber}', this.value)" 
                            class="mt-1 px-3 py-1 rounded text-sm font-medium ${
                                order.status === 'Pending' ? 'bg-orange-100 text-orange-800' :
                                order.status === 'Paid' ? 'bg-blue-100 text-blue-800' :
                                'bg-green-100 text-green-800'
                            }">
                        <option value="Pending" ${order.status === 'Pending' ? 'selected' : ''}>Pending</option>
                        <option value="Paid" ${order.status === 'Paid' ? 'selected' : ''}>Paid</option>
                        <option value="Delivered" ${order.status === 'Delivered' ? 'selected' : ''}>Delivered</option>
                    </select>
                </div>
            </div>
            <div class="text-sm text-gray-600">
                ${order.items.map(item => `${item.name} x${item.quantity}`).join(', ')}
            </div>
        </div>
    `).join('');
}

function updateOrderStatus(orderNumber, newStatus) {
    const order = orders.find(o => o.orderNumber === orderNumber);
    if (order) {
        order.status = newStatus;
        saveData();
        updateAdminStats();
        renderAdminOrders();
    }
}

function renderAdminProducts() {
    const container = document.getElementById('productsContent');
    container.innerHTML = products.map(p => `
        <div class="bg-white rounded-lg shadow p-4">
            <img src="${p.image}" alt="${p.name}" class="w-full h-40 object-cover rounded mb-3">
            <h4 class="font-bold mb-1">${p.name}</h4>
            <p class="text-sm text-gray-600 mb-2">${p.description}</p>
            <div class="flex justify-between items-center mb-3">
                <span class="font-bold text-lg">${p.price.toLocaleString()}₮</span>
                <span class="text-sm">Stock: ${p.stock}</span>
            </div>
            <div class="flex gap-2">
                <button onclick="editProduct(${p.id})" class="flex-1 bg-blue-600 hover:bg-blue-700 text-white py-2 rounded">
                    ✏️ Засах
                </button>
                <button onclick="deleteProduct(${p.id})" class="flex-1 bg-red-600 hover:bg-red-700 text-white py-2 rounded">
                    🗑️ Устгах
                </button>
            </div>
        </div>
    `).join('');
}

function showProductForm() {
    document.getElementById('modalTitle').textContent = 'Бараа нэмэх';
    document.getElementById('editProductId').value = '';
    document.getElementById('productName').value = '';
    document.getElementById('productPrice').value = '';
    document.getElementById('productDescription').value = '';
    document.getElementById('productImage').value = '';
    document.getElementById('productStock').value = '';
    document.getElementById('productModal').classList.remove('hidden');
}

function editProduct(productId) {
    const product = products.find(p => p.id === productId);
    if (product) {
        document.getElementById('modalTitle').textContent = 'Бараа засах';
        document.getElementById('editProductId').value = product.id;
        document.getElementById('productName').value = product.name;
        document.getElementById('productPrice').value = product.price;
        document.getElementById('productDescription').value = product.description;
        document.getElementById('productImage').value = product.image;
        document.getElementById('productStock').value = product.stock;
        document.getElementById('productModal').classList.remove('hidden');
    }
}

function closeProductModal() {
    document.getElementById('productModal').classList.add('hidden');
}

function saveProduct() {
    const id = document.getElementById('editProductId').value;
    const name = document.getElementById('productName').value.trim();
    const price = parseInt(document.getElementById('productPrice').value);
    const description = document.getElementById('productDescription').value.trim();
    const image = document.getElementById('productImage').value.trim();
    const stock = parseInt(document.getElementById('productStock').value) || 0;
    
    if (!name || !price) {
        alert('❌ Нэр, үнэ оруулна уу');
        return;
    }
    
    if (id) {
        const product = products.find(p => p.id === parseInt(id));
        if (product) {
            product.name = name;
            product.price = price;
            product.description = description;
            product.image = image;
            product.stock = stock;
        }
    } else {
        const newProduct = {
            id: Date.now(),
            name,
            price,
            description,
            image,
            stock
        };
        products.push(newProduct);
    }
    
    saveData();
    renderProducts();
    renderAdminProducts();
    closeProductModal();
}

function deleteProduct(productId) {
    if (confirm('Устгахдаа итгэлтэй байна уу?')) {
        products = products.filter(p => p.id !== productId);
        saveData();
        renderProducts();
        renderAdminProducts();
    }
}

// Phone input formatting
document.getElementById('customerPhone').addEventListener('input', function(e) {
    this.value = this.value.replace(/\D/g, '').slice(0, 8);
});

// Admin password enter key
document.getElementById('adminPassword').addEventListener('keypress', function(e) {
    if (e.key === 'Enter') adminLogin();
});
</script>

</body>
</html>
