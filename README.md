# Lyongym-
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lyon Gym - Sistema de Administración</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Firebase SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-firestore-compat.js"></script>
    <style>
        body {
            box-sizing: border-box;
        }
        .military-green { background-color: #2d3748; }
        .military-green-dark { background-color: #1a202c; }
        .yellow-accent { color: #fbbf24; }
        .yellow-bg { background-color: #fbbf24; }
        .yellow-hover:hover { background-color: #f59e0b; }
    </style>
</head>
<body class="military-green min-h-full">
    <main class="min-h-full flex items-center justify-center px-4 py-12">
        <div class="max-w-md w-full space-y-8">
            <!-- Logo y título -->
            <div class="text-center">
                <div class="mx-auto h-20 w-20 mb-4 rounded-full overflow-hidden bg-white p-1">
                    <img 
                        src="https://lh3.googleusercontent.com/d/1KSyENtrfz23N2O3URDDjOIaQmgHoN5de" 
                        alt="Lyon Gym Logo" 
                        class="w-full h-full object-cover rounded-full"
                        onerror="this.src=''; this.alt='Logo no disponible'; this.style.display='none';"
                    >
                </div>
                <h1 class="text-3xl font-bold text-white mb-2">Lyon Gym</h1>
                <p class="text-gray-300">Sistema de Administración</p>
            </div>

            <!-- Formulario de Login -->
            <div id="loginSection" class="military-green-dark rounded-lg shadow-xl p-8">
                <!-- Selector de Tipo de Usuario -->
                <div class="mb-6">
                    <label class="block text-sm font-medium text-gray-300 mb-3">
                        Tipo de Usuario
                    </label>
                    <div class="grid grid-cols-2 gap-3">
                        <button 
                            id="ownerBtn" 
                            type="button"
                            class="user-type-btn px-4 py-3 border-2 border-gray-600 rounded-lg text-center transition-all hover:border-yellow-500 focus:outline-none focus:border-yellow-500"
                        >
                            <div class="text-2xl mb-1">👑</div>
                            <div class="text-sm font-medium text-white">Dueños</div>
                            <div class="text-xs text-gray-400">Acceso completo</div>
                        </button>
                        <button 
                            id="teacherBtn" 
                            type="button"
                            class="user-type-btn px-4 py-3 border-2 border-gray-600 rounded-lg text-center transition-all hover:border-yellow-500 focus:outline-none focus:border-yellow-500"
                        >
                            <div class="text-2xl mb-1">🏃‍♂️</div>
                            <div class="text-sm font-medium text-white">Profesores</div>
                            <div class="text-xs text-gray-400">Acceso limitado</div>
                        </button>
                    </div>
                </div>

                <form id="loginForm" class="space-y-6">
                    <div>
                        <label for="username" class="block text-sm font-medium text-gray-300 mb-2">
                            Usuario
                        </label>
                        <input 
                            id="username" 
                            name="username" 
                            type="text" 
                            required 
                            class="w-full px-3 py-2 border border-gray-600 rounded-md shadow-sm bg-gray-700 text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:border-yellow-500"
                            placeholder="Ingresa tu usuario"
                        >
                    </div>

                    <div>
                        <label for="password" class="block text-sm font-medium text-gray-300 mb-2">
                            Contraseña
                        </label>
                        <input 
                            id="password" 
                            name="password" 
                            type="password" 
                            required 
                            class="w-full px-3 py-2 border border-gray-600 rounded-md shadow-sm bg-gray-700 text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:border-yellow-500"
                            placeholder="••••••••"
                        >
                    </div>

                    <div>
                        <button 
                            type="submit" 
                            class="w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-black yellow-bg yellow-hover focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-yellow-500 transition-colors"
                        >
                            Iniciar Sesión
                        </button>
                    </div>
                </form>

                <!-- Mensajes de estado -->
                <div id="statusMessage" class="mt-4 text-center text-sm hidden">
                    <p id="statusText"></p>
                </div>
            </div>

            <!-- Panel Principal del Sistema -->
            <div id="systemPanel" class="military-green-dark rounded-lg shadow-xl p-8 hidden">
                <!-- Header del usuario -->
                <div class="text-center mb-6">
                    <div id="userIcon" class="mx-auto h-12 w-12 flex items-center justify-center rounded-full yellow-bg mb-4">
                        <span class="text-lg font-bold text-black">✓</span>
                    </div>
                    <h2 class="text-xl font-bold text-white mb-2">Bienvenido</h2>
                    <p id="userInfo" class="text-gray-300 mb-2"></p>
                    <p id="userRole" class="text-sm yellow-accent mb-4"></p>
                </div>

                <!-- Navegación por pestañas -->
                <div class="grid grid-cols-3 gap-2 mb-6">
                    <button id="cajaTab" class="tab-btn px-2 py-2 rounded-lg text-xs font-medium transition-colors yellow-bg text-black">
                        💰 Caja
                    </button>
                    <button id="asistenciasTab" class="tab-btn px-2 py-2 rounded-lg text-xs font-medium transition-colors border border-gray-600 text-gray-300 hover:bg-gray-700">
                        📋 Asistencias
                    </button>
                    <button id="bebidasTab" class="tab-btn px-2 py-2 rounded-lg text-xs font-medium transition-colors border border-gray-600 text-gray-300 hover:bg-gray-700">
                        🥤 Bebidas
                    </button>
                    <button id="inventarioTab" class="tab-btn px-2 py-2 rounded-lg text-xs font-medium transition-colors border border-gray-600 text-gray-300 hover:bg-gray-700">
                        📦 Inventario
                    </button>
                    <button id="clientesTab" class="tab-btn px-2 py-2 rounded-lg text-xs font-medium transition-colors border border-gray-600 text-gray-300 hover:bg-gray-700">
                        👥 Clientes
                    </button>
                    <button id="empleadosTab" class="tab-btn px-2 py-2 rounded-lg text-xs font-medium transition-colors border border-gray-600 text-gray-300 hover:bg-gray-700 hidden">
                        👨‍💼 Empleados
                    </button>
                    <button id="usuariosTab" class="tab-btn px-2 py-2 rounded-lg text-xs font-medium transition-colors border border-gray-600 text-gray-300 hover:bg-gray-700 hidden">
                        👤 Usuarios
                    </button>
                    <button id="recaudacionTab" class="tab-btn px-2 py-2 rounded-lg text-xs font-medium transition-colors border border-gray-600 text-gray-300 hover:bg-gray-700 hidden">
                        📊 Recaudación
                    </button>
                </div>

                <!-- Sistema de bloqueo para profesores -->
                <div id="teacherLockScreen" class="fixed inset-0 bg-black bg-opacity-80 flex items-center justify-center z-50 hidden">
                    <div class="bg-red-900 bg-opacity-90 rounded-lg p-8 max-w-md w-full mx-4 border-2 border-red-600 shadow-2xl">
                        <div class="text-center">
                            <div class="mx-auto h-20 w-20 bg-red-600 rounded-full flex items-center justify-center mb-6 shadow-lg">
                                <span class="text-3xl">🔒</span>
                            </div>
                            <h3 class="text-2xl font-bold text-white mb-4">Funciones Bloqueadas</h3>
                            <p class="text-red-200 mb-6 text-lg">Las funciones se desbloquearán cuando inicies tu turno</p>
                            <button id="startShiftBtn" class="px-8 py-4 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors font-bold text-lg shadow-lg">
                                🟢 Comenzar Turno
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Panel de Caja -->
                <div id="cajaPanel">
                    <h3 class="text-lg font-bold text-white mb-4">💰 Sistema de Caja</h3>
                    
                    <!-- Productos disponibles -->
                    <div class="mb-6">
                        <div class="flex justify-between items-center mb-3">
                            <h4 class="text-sm font-medium text-gray-300">🛍️ Productos Disponibles</h4>
                            <button id="addProductBtn" class="px-3 py-1 text-xs yellow-bg text-black rounded yellow-hover transition-colors hidden">
                                ➕ Agregar
                            </button>
                        </div>
                        <div id="productsList" class="space-y-2 max-h-40 overflow-y-auto bg-gray-900 rounded-lg p-3 border border-gray-700">
                            <div class="text-center py-4">
                                <div class="text-3xl mb-2">📦</div>
                                <p class="text-gray-400 text-sm">No hay productos disponibles</p>
                            </div>
                        </div>
                    </div>

                    <!-- Registro de Ingresos -->
                    <div class="mb-6">
                        <h4 class="text-sm font-medium text-gray-300 mb-3">💰 Registrar Ingreso</h4>
                        <form id="incomeForm" class="space-y-4 bg-gray-900 rounded-lg p-4 border border-gray-700">
                            <div>
                                <label for="incomeType" class="block text-xs text-gray-400 mb-1">Tipo de Ingreso</label>
                                <select id="incomeType" required class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500">
                                    <option value="">Seleccionar tipo</option>
                                    <option value="daily_class">🏃‍♂️ Clase Diaria</option>
                                    <option value="monthly_fee">📅 Cuota Mensual</option>
                                    <option value="drink">🥤 Bebida</option>
                                    <option value="product">📦 Producto</option>
                                </select>
                            </div>
                            
                            <!-- Campos específicos para cada tipo -->
                            <div id="dailyClassFields" class="hidden">
                                <div>
                                    <label for="dailyAmount" class="block text-xs text-gray-400 mb-1">Monto</label>
                                    <input 
                                        id="dailyAmount" 
                                        type="number" 
                                        step="0.01" 
                                        min="0" 
                                        placeholder="0.00"
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                            </div>
                            
                            <div id="monthlyFeeFields" class="hidden space-y-3">
                                <div>
                                    <label for="clientSelect" class="block text-xs text-gray-400 mb-1">Cliente</label>
                                    <select id="clientSelect" class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500">
                                        <option value="">Seleccionar cliente</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="feeAmount" class="block text-xs text-gray-400 mb-1">Monto de Cuota</label>
                                    <input 
                                        id="feeAmount" 
                                        type="number" 
                                        step="0.01" 
                                        min="0" 
                                        placeholder="0.00"
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                            </div>
                            
                            <div id="drinkFields" class="hidden">
                                <div>
                                    <label for="drinkSelect" class="block text-xs text-gray-400 mb-1">Bebida</label>
                                    <select id="drinkSelect" class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500">
                                        <option value="">Seleccionar bebida</option>
                                    </select>
                                </div>
                            </div>
                            
                            <div id="productFields" class="hidden">
                                <div>
                                    <label for="productSelect" class="block text-xs text-gray-400 mb-1">Producto</label>
                                    <select id="productSelect" class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500">
                                        <option value="">Seleccionar producto</option>
                                    </select>
                                </div>
                            </div>
                            
                            <!-- Método de pago -->
                            <div>
                                <label class="block text-xs text-gray-400 mb-2">💳 Método de Pago</label>
                                <div class="flex space-x-4 mb-3">
                                    <label class="flex items-center">
                                        <input type="radio" name="paymentMethod" value="efectivo" checked class="mr-2 text-yellow-500 focus:ring-yellow-500">
                                        <span class="text-white text-sm">💵 Efectivo</span>
                                    </label>
                                    <label class="flex items-center">
                                        <input type="radio" name="paymentMethod" value="transferencia" class="mr-2 text-yellow-500 focus:ring-yellow-500">
                                        <span class="text-white text-sm">🏦 Transferencia</span>
                                    </label>
                                </div>
                                <div id="transferDetails" class="hidden">
                                    <input 
                                        id="transferAlias" 
                                        type="text" 
                                        placeholder="Alias de transferencia" 
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500 text-sm"
                                    >
                                </div>
                            </div>
                            
                            <button type="submit" class="w-full px-4 py-3 yellow-bg text-black rounded-lg yellow-hover transition-colors font-medium">
                                💰 Registrar Ingreso
                            </button>
                        </form>
                    </div>
                    
                    <!-- Ingresos del día -->
                    <div class="mb-6">
                        <div class="flex justify-between items-center mb-3">
                            <h4 class="text-sm font-medium text-gray-300">📊 Ingresos de Hoy</h4>
                            <span id="todayIncomeTotal" class="text-lg font-bold text-green-400">$0.00</span>
                        </div>
                        <div id="todayIncomes" class="space-y-2 max-h-64 overflow-y-auto bg-gray-900 rounded-lg p-3 border border-gray-700">
                            <div class="text-center py-6">
                                <div class="text-3xl mb-2">💰</div>
                                <p class="text-gray-400 text-sm">No hay ingresos registrados hoy</p>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Botón de reporte diario (solo profesores) -->
                    <div id="dailyReportSection" class="hidden">
                        <button id="generateReportBtn" class="w-full px-4 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors font-medium mb-4">
                            📋 Generar Reporte Diario
                        </button>
                    </div>
                </div>

                <!-- Panel de Asistencias -->
                <div id="asistenciasPanel" class="hidden">
                    <h3 class="text-lg font-bold text-white mb-4">📋 Registro de Asistencias</h3>
                    
                    <!-- Formulario para registrar asistencia (solo profesores) -->
                    <div id="attendanceForm" class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600 hidden">
                        <h4 class="text-sm font-medium yellow-accent mb-3">✅ Registrar Asistencia</h4>
                        <form id="addAttendanceForm" class="space-y-4">
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label for="clientName" class="block text-xs text-gray-400 mb-1">Nombre</label>
                                    <input 
                                        id="clientName" 
                                        type="text" 
                                        placeholder="Nombre del cliente" 
                                        required
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                                <div>
                                    <label for="clientLastName" class="block text-xs text-gray-400 mb-1">Apellido</label>
                                    <input 
                                        id="clientLastName" 
                                        type="text" 
                                        placeholder="Apellido del cliente" 
                                        required
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                            </div>
                            <button type="submit" class="w-full px-4 py-3 yellow-bg text-black rounded-lg yellow-hover transition-colors font-medium">
                                ✅ Registrar Asistencia
                            </button>
                        </form>
                    </div>

                    <!-- Lista de asistencias del día -->
                    <div>
                        <div class="flex justify-between items-center mb-3">
                            <h4 class="text-sm font-medium text-gray-300">📝 Asistencias de Hoy</h4>
                            <span id="todayCount" class="text-sm text-gray-400">Total: <span class="text-green-400 font-medium">0</span></span>
                        </div>
                        <div id="todayAttendances" class="space-y-2 max-h-64 overflow-y-auto bg-gray-900 rounded-lg p-3 border border-gray-700">
                            <div class="text-center py-8">
                                <div class="text-4xl mb-2">📋</div>
                                <p class="text-gray-400 text-sm">No hay asistencias registradas hoy</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Panel de Bebidas -->
                <div id="bebidasPanel" class="hidden">
                    <h3 class="text-lg font-bold text-white mb-4">🥤 Control de Bebidas</h3>
                    
                    <!-- Stock de bebidas -->
                    <div class="mb-6">
                        <h4 class="text-sm font-medium text-gray-300 mb-3">📦 Stock Disponible</h4>
                        <div id="drinkStock" class="space-y-2 max-h-64 overflow-y-auto">
                            <!-- Se renderiza dinámicamente -->
                        </div>
                    </div>

                    <!-- Formulario para agregar stock -->
                    <div class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600">
                        <h4 class="text-sm font-medium yellow-accent mb-3">📦 Agregar Stock</h4>
                        <form id="addStockForm" class="space-y-3">
                            <div>
                                <label for="drinkType" class="block text-xs text-gray-400 mb-1">Tipo de bebida</label>
                                <select id="drinkType" required class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500">
                                    <option value="">Seleccionar bebida</option>
                                    <option value="monster">🟢 Monster</option>
                                    <option value="speed_grande">🔵 Speed Grande</option>
                                    <option value="speed_chico">🔵 Speed Chico</option>
                                    <option value="powerade_grande">🟡 Powerade Grande</option>
                                    <option value="powerade_chico">🟡 Powerade Chico</option>
                                    <option value="agua_grande">💧 Agua Grande</option>
                                    <option value="agua_chica">💧 Agua Chica</option>
                                </select>
                            </div>
                            <div>
                                <label for="stockQuantity" class="block text-xs text-gray-400 mb-1">Cantidad a agregar</label>
                                <input 
                                    id="stockQuantity" 
                                    type="number" 
                                    placeholder="Cantidad" 
                                    min="1" 
                                    required
                                    class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                >
                            </div>
                            <button type="submit" class="w-full px-4 py-3 yellow-bg text-black rounded-lg yellow-hover transition-colors font-medium">
                                ✅ Agregar al Stock
                            </button>
                        </form>
                    </div>

                    <!-- Formulario para editar precios (solo dueños) -->
                    <div id="editPricesForm" class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600 hidden">
                        <h4 class="text-sm font-medium yellow-accent mb-3">💲 Configurar Precios</h4>
                        <div id="priceEditList" class="space-y-3">
                            <!-- Se renderiza dinámicamente -->
                        </div>
                    </div>

                    <!-- Formulario para reducir stock (solo dueños) -->
                    <div id="reduceStockForm" class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600 hidden">
                        <h4 class="text-sm font-medium text-red-300 mb-3">📉 Reducir Stock</h4>
                        <form id="reduceStockFormElement" class="space-y-3">
                            <div>
                                <select id="reducedrinkType" required class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-red-500">
                                    <option value="">Seleccionar bebida</option>
                                    <option value="monster">🟢 Monster</option>
                                    <option value="speed_grande">🔵 Speed Grande</option>
                                    <option value="speed_chico">🔵 Speed Chico</option>
                                    <option value="powerade_grande">🟡 Powerade Grande</option>
                                    <option value="powerade_chico">🟡 Powerade Chico</option>
                                    <option value="agua_grande">💧 Agua Grande</option>
                                    <option value="agua_chica">💧 Agua Chica</option>
                                </select>
                            </div>
                            <div>
                                <input 
                                    id="reduceQuantity" 
                                    type="number" 
                                    placeholder="Cantidad a reducir" 
                                    min="1" 
                                    required
                                    class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-red-500"
                                >
                            </div>
                            <button type="submit" class="w-full px-4 py-3 bg-red-600 text-white rounded-lg hover:bg-red-700 transition-colors font-medium">
                                📉 Reducir Stock
                            </button>
                        </form>
                    </div>
                </div>

                <!-- Panel de Inventario -->
                <div id="inventarioPanel" class="hidden">
                    <h3 class="text-lg font-bold text-white mb-4">📦 Control de Inventario</h3>
                    
                    <!-- Stock de inventario -->
                    <div class="mb-6">
                        <h4 class="text-sm font-medium text-gray-300 mb-3">📋 Stock Disponible</h4>
                        <div id="inventoryStock" class="space-y-2 max-h-64 overflow-y-auto">
                            <!-- Se renderiza dinámicamente -->
                        </div>
                    </div>

                    <!-- Formulario para agregar stock -->
                    <div class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600">
                        <h4 class="text-sm font-medium yellow-accent mb-3">📦 Agregar Stock</h4>
                        <form id="addInventoryStockForm" class="space-y-3">
                            <div>
                                <label for="inventoryType" class="block text-xs text-gray-400 mb-1">Tipo de producto</label>
                                <select id="inventoryType" required class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500">
                                    <option value="">Seleccionar producto</option>
                                    <option value="papel_higienico">🧻 Papel Higiénico</option>
                                </select>
                            </div>
                            <div>
                                <label for="inventoryQuantity" class="block text-xs text-gray-400 mb-1">Cantidad a agregar</label>
                                <input 
                                    id="inventoryQuantity" 
                                    type="number" 
                                    placeholder="Cantidad" 
                                    min="1" 
                                    required
                                    class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                >
                            </div>
                            <button type="submit" class="w-full px-4 py-3 yellow-bg text-black rounded-lg yellow-hover transition-colors font-medium">
                                ✅ Agregar al Stock
                            </button>
                        </form>
                    </div>

                    <!-- Formulario para reducir stock (solo dueños) -->
                    <div id="reduceInventoryStockForm" class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600 hidden">
                        <h4 class="text-sm font-medium text-red-300 mb-3">📉 Reducir Stock</h4>
                        <form id="reduceInventoryStockFormElement" class="space-y-3">
                            <div>
                                <select id="reduceInventoryType" required class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-red-500">
                                    <option value="">Seleccionar producto</option>
                                    <option value="papel_higienico">🧻 Papel Higiénico</option>
                                </select>
                            </div>
                            <div>
                                <input 
                                    id="reduceInventoryQuantity" 
                                    type="number" 
                                    placeholder="Cantidad a reducir" 
                                    min="1" 
                                    required
                                    class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-red-500"
                                >
                            </div>
                            <button type="submit" class="w-full px-4 py-3 bg-red-600 text-white rounded-lg hover:bg-red-700 transition-colors font-medium">
                                📉 Reducir Stock
                            </button>
                        </form>
                    </div>
                </div>

                <!-- Panel de Clientes -->
                <div id="clientesPanel" class="hidden">
                    <h3 class="text-lg font-bold text-white mb-4">👥 Base de Datos de Clientes</h3>
                    
                    <!-- Formulario para agregar cliente (solo dueños) -->
                    <div id="addClientForm" class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600 hidden">
                        <h4 class="text-sm font-medium yellow-accent mb-3">➕ Agregar Cliente</h4>
                        <form id="addClientFormElement" class="space-y-4">
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label for="clientFirstName" class="block text-xs text-gray-400 mb-1">Nombre</label>
                                    <input 
                                        id="clientFirstName" 
                                        type="text" 
                                        placeholder="Nombre del cliente" 
                                        required
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                                <div>
                                    <label for="clientLastNameDB" class="block text-xs text-gray-400 mb-1">Apellido</label>
                                    <input 
                                        id="clientLastNameDB" 
                                        type="text" 
                                        placeholder="Apellido del cliente" 
                                        required
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                            </div>
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label for="clientPhone" class="block text-xs text-gray-400 mb-1">Teléfono</label>
                                    <input 
                                        id="clientPhone" 
                                        type="tel" 
                                        placeholder="Número de teléfono" 
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>

                            </div>
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label for="clientAmount" class="block text-xs text-gray-400 mb-1">Monto de Cuota Mensual</label>
                                    <input 
                                        id="clientAmount" 
                                        type="number" 
                                        step="0.01" 
                                        min="0" 
                                        placeholder="0.00" 
                                        required
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                                <div>
                                    <label for="clientPaymentDate" class="block text-xs text-gray-400 mb-1">Fecha de Pago</label>
                                    <input 
                                        id="clientPaymentDate" 
                                        type="date" 
                                        required
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                            </div>
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label for="clientPaymentMethod" class="block text-xs text-gray-400 mb-1">Método de Pago</label>
                                    <select id="clientPaymentMethod" required class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500">
                                        <option value="">Seleccionar método</option>
                                        <option value="efectivo">💵 Efectivo</option>
                                        <option value="transferencia">🏦 Transferencia</option>
                                    </select>
                                </div>
                                <div id="clientAliasDiv" class="hidden">
                                    <label for="clientAlias" class="block text-xs text-gray-400 mb-1">Alias de Transferencia</label>
                                    <input 
                                        id="clientAlias" 
                                        type="text" 
                                        placeholder="Alias usado" 
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                            </div>
                            <button type="submit" class="w-full px-4 py-3 yellow-bg text-black rounded-lg yellow-hover transition-colors font-medium">
                                ✅ Agregar Cliente
                            </button>
                        </form>
                    </div>

                    <!-- Resumen de clientes -->
                    <div class="mb-6 grid grid-cols-3 gap-3">
                        <div class="p-3 bg-green-900 bg-opacity-50 rounded-lg border border-green-600">
                            <h5 class="text-xs font-medium text-green-300 mb-1">✅ Al Día</h5>
                            <p id="clientsPaid" class="text-lg font-bold text-green-400">0</p>
                        </div>
                        <div class="p-3 bg-yellow-900 bg-opacity-50 rounded-lg border border-yellow-600">
                            <h5 class="text-xs font-medium text-yellow-300 mb-1">⚠️ Por Vencer</h5>
                            <p id="clientsExpiring" class="text-lg font-bold text-yellow-400">0</p>
                        </div>
                        <div class="p-3 bg-red-900 bg-opacity-50 rounded-lg border border-red-600">
                            <h5 class="text-xs font-medium text-red-300 mb-1">❌ Vencidas</h5>
                            <p id="clientsOverdue" class="text-lg font-bold text-red-400">0</p>
                        </div>
                    </div>

                    <!-- Lista de clientes -->
                    <div>
                        <div class="flex justify-between items-center mb-3">
                            <h4 class="text-sm font-medium text-gray-300">📋 Lista de Clientes</h4>
                            <button id="addClientBtn" class="px-3 py-1 text-xs yellow-bg text-black rounded yellow-hover transition-colors hidden">
                                ➕ Agregar
                            </button>
                        </div>
                        <div id="clientsList" class="space-y-2 max-h-64 overflow-y-auto bg-gray-900 rounded-lg p-3 border border-gray-700">
                            <div class="text-center py-8">
                                <div class="text-4xl mb-2">👥</div>
                                <p class="text-gray-400 text-sm">No hay clientes registrados</p>
                                <p class="text-gray-500 text-xs mt-2">Los dueños pueden agregar clientes usando el botón "Agregar"</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Panel de Empleados (solo dueños) -->
                <div id="empleadosPanel" class="hidden">
                    <h3 class="text-lg font-bold text-white mb-4">👨‍💼 Control de Empleados</h3>
                    
                    <!-- Resumen de empleados activos -->
                    <div class="mb-6 grid grid-cols-2 gap-4">
                        <div class="p-4 bg-green-900 bg-opacity-50 rounded-lg border border-green-600">
                            <h5 class="text-sm font-medium text-green-300 mb-2">✅ En Turno</h5>
                            <p id="employeesActive" class="text-xl font-bold text-green-400">0</p>
                        </div>
                        <div class="p-4 bg-gray-900 bg-opacity-50 rounded-lg border border-gray-600">
                            <h5 class="text-sm font-medium text-gray-300 mb-2">👥 Total Empleados</h5>
                            <p id="employeesTotal" class="text-xl font-bold text-gray-400">0</p>
                        </div>
                    </div>

                    <!-- Lista de empleados y sus turnos -->
                    <div>
                        <h4 class="text-sm font-medium text-gray-300 mb-3">📋 Registro de Turnos</h4>
                        <div id="employeeShiftsList" class="space-y-2 max-h-64 overflow-y-auto bg-gray-900 rounded-lg p-3 border border-gray-700">
                            <div class="text-center py-8">
                                <div class="text-4xl mb-2">👨‍💼</div>
                                <p class="text-gray-400 text-sm">No hay registros de turnos</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Panel de Usuarios (solo dueños) -->
                <div id="usuariosPanel" class="hidden">
                    <h3 class="text-lg font-bold text-white mb-4">👤 Gestión de Usuarios</h3>
                    
                    <!-- Formulario para crear usuario -->
                    <div class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600">
                        <h4 class="text-sm font-medium yellow-accent mb-3">➕ Crear Usuario Profesor</h4>
                        <form id="createUserForm" class="space-y-4">
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label for="newUsername" class="block text-xs text-gray-400 mb-1">Usuario</label>
                                    <input 
                                        id="newUsername" 
                                        type="text" 
                                        placeholder="Nombre de usuario" 
                                        required
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                                <div>
                                    <label for="newPassword" class="block text-xs text-gray-400 mb-1">Contraseña</label>
                                    <input 
                                        id="newPassword" 
                                        type="password" 
                                        placeholder="Contraseña" 
                                        required
                                        class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                    >
                                </div>
                            </div>
                            <div>
                                <label for="teacherName" class="block text-xs text-gray-400 mb-1">Nombre del Profesor</label>
                                <input 
                                    id="teacherName" 
                                    type="text" 
                                    placeholder="Nombre completo del profesor" 
                                    required
                                    class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                >
                            </div>
                            <button type="submit" class="w-full px-4 py-3 yellow-bg text-black rounded-lg yellow-hover transition-colors font-medium">
                                ✅ Crear Usuario
                            </button>
                        </form>
                    </div>

                    <!-- Lista de usuarios -->
                    <div>
                        <h4 class="text-sm font-medium text-gray-300 mb-3">📋 Usuarios Registrados</h4>
                        <div id="usersList" class="space-y-2 max-h-64 overflow-y-auto bg-gray-900 rounded-lg p-3 border border-gray-700">
                            <!-- Se renderiza dinámicamente -->
                        </div>
                    </div>
                </div>

                <!-- Panel de Recaudación (solo dueños) -->
                <div id="recaudacionPanel" class="hidden">
                    <h3 class="text-lg font-bold text-white mb-4">📊 Recaudación</h3>
                    
                    <!-- Filtros de período -->
                    <div class="mb-6 p-4 bg-gray-800 rounded-lg border border-gray-600">
                        <h4 class="text-sm font-medium yellow-accent mb-3">📅 Período</h4>
                        <div class="grid grid-cols-3 gap-2 mb-4">
                            <button id="dailyBtn" class="period-btn px-3 py-2 text-xs rounded yellow-bg text-black">Diario</button>
                            <button id="weeklyBtn" class="period-btn px-3 py-2 text-xs rounded border border-gray-600 text-gray-300">Semanal</button>
                            <button id="monthlyBtn" class="period-btn px-3 py-2 text-xs rounded border border-gray-600 text-gray-300">Mensual</button>
                        </div>
                        <input 
                            id="selectedDate" 
                            type="date" 
                            class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white focus:outline-none focus:ring-2 focus:ring-yellow-500"
                        >
                    </div>

                    <!-- Resumen de recaudación -->
                    <div class="mb-6 grid grid-cols-2 gap-4">
                        <div class="p-4 bg-green-900 bg-opacity-50 rounded-lg border border-green-600">
                            <h5 class="text-sm font-medium text-green-300 mb-2">💰 Ingresos</h5>
                            <p id="totalIncome" class="text-xl font-bold text-green-400">$0.00</p>
                            <div class="text-xs text-green-300 mt-1">
                                <div>💵 Efectivo: <span id="incomeEffective">$0.00</span></div>
                                <div>🏦 Transferencia: <span id="incomeTransfer">$0.00</span></div>
                            </div>
                        </div>
                        <div class="p-4 bg-blue-900 bg-opacity-50 rounded-lg border border-blue-600">
                            <h5 class="text-sm font-medium text-blue-300 mb-2">📊 Resumen</h5>
                            <p id="totalTransactions" class="text-xl font-bold text-blue-400">0</p>
                            <div class="text-xs text-blue-300 mt-1">
                                <div>Transacciones</div>
                            </div>
                        </div>
                    </div>

                    <!-- Lista de transacciones -->
                    <div>
                        <h4 class="text-sm font-medium text-gray-300 mb-3">📋 Detalle de Transacciones</h4>
                        <div id="transactionsList" class="space-y-2 max-h-64 overflow-y-auto bg-gray-900 rounded-lg p-3 border border-gray-700">
                            <div class="text-center py-8">
                                <div class="text-4xl mb-2">📊</div>
                                <p class="text-gray-400 text-sm">No hay transacciones en este período</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Modal para agregar productos -->
                <div id="addProductModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
                    <div class="bg-gray-800 rounded-lg p-6 max-w-sm w-full mx-4 border border-gray-600">
                        <h3 class="text-lg font-bold text-white mb-4">➕ Agregar Producto</h3>
                        <form id="addProductForm" class="space-y-4">
                            <div>
                                <label for="productName" class="block text-sm font-medium text-gray-300 mb-2">
                                    Nombre del Producto
                                </label>
                                <input 
                                    id="productName" 
                                    type="text" 
                                    required 
                                    placeholder="Ej: Proteína, Suplemento, etc."
                                    class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                >
                            </div>
                            <div>
                                <label for="productPrice" class="block text-sm font-medium text-gray-300 mb-2">
                                    Precio
                                </label>
                                <input 
                                    id="productPrice" 
                                    type="number" 
                                    step="0.01" 
                                    min="0" 
                                    required 
                                    placeholder="0.00"
                                    class="w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                >
                            </div>
                            <div class="flex space-x-3 mt-6">
                                <button type="button" id="cancelAddProduct" class="flex-1 px-4 py-2 border border-gray-600 rounded-lg text-gray-300 hover:bg-gray-700 transition-colors">
                                    Cancelar
                                </button>
                                <button type="submit" class="flex-1 px-4 py-2 yellow-bg text-black rounded-lg yellow-hover transition-colors font-medium">
                                    Crear
                                </button>
                            </div>
                        </form>
                    </div>
                </div>

                <!-- Modal para reporte diario -->
                <div id="dailyReportModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
                    <div class="bg-gray-800 rounded-lg p-6 max-w-2xl w-full mx-4 border border-gray-600 max-h-[90vh] overflow-y-auto">
                        <div class="flex justify-between items-center mb-4">
                            <h3 class="text-lg font-bold text-white">📋 Reporte Diario</h3>
                            <button id="closeDailyReport" class="text-gray-400 hover:text-white text-xl">✕</button>
                        </div>
                        <div class="mb-4">
                            <textarea 
                                id="reportContent" 
                                readonly 
                                class="w-full h-96 px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white text-sm font-mono resize-none focus:outline-none focus:ring-2 focus:ring-yellow-500"
                                placeholder="El reporte se generará aquí..."
                            ></textarea>
                        </div>
                        <div class="flex space-x-3">
                            <button id="copyReportBtn" class="flex-1 px-4 py-2 yellow-bg text-black rounded-lg yellow-hover transition-colors font-medium">
                                📋 Copiar Reporte
                            </button>
                            <button id="closeDailyReportBtn" class="px-4 py-2 border border-gray-600 rounded-lg text-gray-300 hover:bg-gray-700 transition-colors">
                                Cerrar
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Botón de logout -->
                <div class="mt-6 pt-4 border-t border-gray-600 text-center">
                    <button 
                        id="logoutBtn" 
                        class="px-4 py-2 border border-gray-600 rounded-md text-gray-300 hover:bg-gray-700 transition-colors"
                    >
                        👋 Cerrar Sesión
                    </button>
                </div>
            </div>
        </div>
    </main>

    <script>
        // Configuración de Firebase
        const firebaseConfig = {
            apiKey: "AIzaSyDf3Tl0dkBwvyVfMdBsV1AHKK1SLhxvkFw",
            authDomain: "lyon-gym-sistema.firebaseapp.com",
            projectId: "lyon-gym-sistema",
            storageBucket: "lyon-gym-sistema.firebasestorage.app",
            messagingSenderId: "1",
            appId: "1:1:web:ddd1f92cc11f7269d6847e"
        };

        // Inicializar Firebase
        firebase.initializeApp(firebaseConfig);
        const db = firebase.firestore();

        // Variables globales del sistema
        let currentUser = null;
        let selectedUserType = 'owner';
        let products = [];
        let incomes = [];
        let attendances = [];
        let clients = [];
        let teacherUsers = [];
        let employeeShifts = [];
        let currentShift = null;
        let inventory = {
            papel_higienico: { name: 'Papel Higiénico', stock: 0, icon: '🧻' }
        };
        let drinks = {
            monster: { name: 'Monster', stock: 0, price: 0, icon: '🟢' },
            speed_grande: { name: 'Speed Grande', stock: 0, price: 0, icon: '🔵' },
            speed_chico: { name: 'Speed Chico', stock: 0, price: 0, icon: '🔵' },
            powerade_grande: { name: 'Powerade Grande', stock: 0, price: 0, icon: '🟡' },
            powerade_chico: { name: 'Powerade Chico', stock: 0, price: 0, icon: '🟡' },
            agua_grande: { name: 'Agua Grande', stock: 0, price: 0, icon: '💧' },
            agua_chica: { name: 'Agua Chica', stock: 0, price: 0, icon: '💧' }
        };

        // Credenciales del sistema
        const credentials = {
            owner: { username: 'administracion2025', password: 'futuracadena', role: 'Dueño', icon: '👑' }
        };

        // Función para obtener credenciales de profesores
        function getTeacherCredentials() {
            const defaultTeacher = { username: 'Profesdelgym', password: 'profes2025', role: 'Profesor', icon: '🏃‍♂️', name: 'Profesor de Prueba' };
            return [defaultTeacher, ...teacherUsers];
        }

        // Referencias DOM
        const loginSection = document.getElementById('loginSection');
        const systemPanel = document.getElementById('systemPanel');
        const statusMessage = document.getElementById('statusMessage');
        const statusText = document.getElementById('statusText');

        // Función para mostrar mensajes
        function showMessage(message, isError = false) {
            statusText.textContent = message;
            statusText.className = isError ? 'text-red-400' : 'text-green-400';
            statusMessage.classList.remove('hidden');
            
            setTimeout(() => {
                statusMessage.classList.add('hidden');
            }, 3000);
        }

        // Funciones de Firebase
        async function saveToFirestore(collection, data, docId = null) {
            try {
                if (docId) {
                    await db.collection(collection).doc(docId).set(data, { merge: true });
                } else {
                    await db.collection(collection).add(data);
                }
                // Backup en localStorage
                saveToLocalStorage();
            } catch (error) {
                console.error('Error saving to Firestore:', error);
                // Fallback a localStorage
                saveToLocalStorage();
            }
        }

        async function loadFromFirestore() {
            try {
                // Cargar productos
                const productsSnapshot = await db.collection('products').get();
                products = productsSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));

                // Cargar ingresos
                const incomesSnapshot = await db.collection('incomes').get();
                incomes = incomesSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));

                // Cargar asistencias
                const attendancesSnapshot = await db.collection('attendances').get();
                attendances = attendancesSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));

                // Cargar clientes
                const clientsSnapshot = await db.collection('clients').get();
                clients = clientsSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));

                // Cargar usuarios profesores
                const teacherUsersSnapshot = await db.collection('teacherUsers').get();
                teacherUsers = teacherUsersSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));

                // Cargar turnos de empleados
                const employeeShiftsSnapshot = await db.collection('employeeShifts').get();
                employeeShifts = employeeShiftsSnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));

                // Cargar inventario
                const inventoryDoc = await db.collection('settings').doc('inventory').get();
                if (inventoryDoc.exists) {
                    inventory = { ...inventory, ...inventoryDoc.data() };
                }

                // Cargar bebidas
                const drinksDoc = await db.collection('settings').doc('drinks').get();
                if (drinksDoc.exists) {
                    drinks = { ...drinks, ...drinksDoc.data() };
                }

                // Backup en localStorage
                saveToLocalStorage();
            } catch (error) {
                console.error('Error loading from Firestore:', error);
                // Fallback a localStorage
                loadFromLocalStorage();
            }
        }

        function saveToLocalStorage() {
            const data = {
                products,
                incomes,
                attendances,
                clients,
                teacherUsers,
                employeeShifts,
                inventory,
                drinks,
                lastUpdate: new Date().toISOString()
            };
            localStorage.setItem('lyonGymSystem', JSON.stringify(data));
        }

        function loadFromLocalStorage() {
            const savedData = localStorage.getItem('lyonGymSystem');
            if (savedData) {
                const data = JSON.parse(savedData);
                products = data.products || [];
                incomes = data.incomes || data.sales || [];
                attendances = data.attendances || [];
                clients = data.clients || [];
                teacherUsers = data.teacherUsers || [];
                employeeShifts = data.employeeShifts || [];
                inventory = data.inventory || inventory;
                drinks = data.drinks || drinks;
            }
        }

        // Función principal para cargar datos
        async function loadData() {
            await loadFromFirestore();
        }

        // Función principal para guardar datos
        async function saveData() {
            // Guardar en localStorage inmediatamente
            saveToLocalStorage();
            
            // Intentar guardar en Firestore
            try {
                // Guardar configuraciones especiales
                await saveToFirestore('settings', inventory, 'inventory');
                await saveToFirestore('settings', drinks, 'drinks');
            } catch (error) {
                console.error('Error saving settings to Firestore:', error);
            }
        }

        // Configurar listeners en tiempo real
        function setupRealtimeListeners() {
            // Listener para productos
            db.collection('products').onSnapshot((snapshot) => {
                products = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                renderProducts();
                saveToLocalStorage();
            });

            // Listener para ingresos
            db.collection('incomes').onSnapshot((snapshot) => {
                incomes = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                renderTodayIncomes();
                updateRecaudacionData();
                saveToLocalStorage();
            });

            // Listener para asistencias
            db.collection('attendances').onSnapshot((snapshot) => {
                attendances = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                renderAttendances();
                saveToLocalStorage();
            });

            // Listener para clientes
            db.collection('clients').onSnapshot((snapshot) => {
                clients = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                renderClients();
                saveToLocalStorage();
            });

            // Listener para usuarios profesores
            db.collection('teacherUsers').onSnapshot((snapshot) => {
                teacherUsers = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                renderUsers();
                saveToLocalStorage();
            });

            // Listener para turnos de empleados
            db.collection('employeeShifts').onSnapshot((snapshot) => {
                employeeShifts = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                renderEmployeeShifts();
                saveToLocalStorage();
            });

            // Listener para inventario
            db.collection('settings').doc('inventory').onSnapshot((doc) => {
                if (doc.exists) {
                    inventory = { ...inventory, ...doc.data() };
                    renderInventoryStock();
                    saveToLocalStorage();
                }
            });

            // Listener para bebidas
            db.collection('settings').doc('drinks').onSnapshot((doc) => {
                if (doc.exists) {
                    drinks = { ...drinks, ...doc.data() };
                    renderDrinkStock();
                    renderProducts();
                    saveToLocalStorage();
                }
            });
        }

        // Selección de tipo de usuario
        document.getElementById('ownerBtn').addEventListener('click', () => {
            selectedUserType = 'owner';
            updateUserTypeSelection();
        });

        document.getElementById('teacherBtn').addEventListener('click', () => {
            selectedUserType = 'teacher';
            updateUserTypeSelection();
        });

        function updateUserTypeSelection() {
            document.querySelectorAll('.user-type-btn').forEach(btn => {
                btn.classList.remove('border-yellow-500', 'yellow-bg');
                btn.classList.add('border-gray-600');
            });
            
            const selectedBtn = selectedUserType === 'owner' ? 'ownerBtn' : 'teacherBtn';
            document.getElementById(selectedBtn).classList.remove('border-gray-600');
            document.getElementById(selectedBtn).classList.add('border-yellow-500', 'yellow-bg');
        }

        // Inicializar selección por defecto
        updateUserTypeSelection();

        // Manejo del login
        document.getElementById('loginForm').addEventListener('submit', (e) => {
            e.preventDefault();
            
            const username = document.getElementById('username').value;
            const password = document.getElementById('password').value;

            if (selectedUserType === 'owner') {
                const userCreds = credentials.owner;
                if (username === userCreds.username && password === userCreds.password) {
                    currentUser = { ...userCreds, username };
                    showLoginSuccess();
                } else {
                    showMessage('Credenciales incorrectas', true);
                }
            } else {
                // Verificar profesores
                const teacherCreds = getTeacherCredentials();
                const foundTeacher = teacherCreds.find(t => t.username === username && t.password === password);
                
                if (foundTeacher) {
                    currentUser = { ...foundTeacher, username };
                    showLoginSuccess();
                } else {
                    showMessage('Credenciales incorrectas', true);
                }
            }
        });

        async function showLoginSuccess() {
            loginSection.classList.add('hidden');
            systemPanel.classList.remove('hidden');
            
            document.getElementById('userIcon').innerHTML = `<span class="text-lg font-bold text-black">${currentUser.icon}</span>`;
            document.getElementById('userInfo').textContent = currentUser.username;
            document.getElementById('userRole').textContent = currentUser.role;

            setupUserInterface();
            setupTabNavigation();
            await loadData();
            setupRealtimeListeners();
            renderAllData();
            
            showMessage(`¡Bienvenido, ${currentUser.role}!`);
        }

        function setupUserInterface() {
            const isOwner = currentUser.role === 'Dueño';
            
            // Mostrar/ocultar elementos según el rol
            document.getElementById('recaudacionTab').classList.toggle('hidden', !isOwner);
            document.getElementById('empleadosTab').classList.toggle('hidden', !isOwner);
            document.getElementById('usuariosTab').classList.toggle('hidden', !isOwner);
            document.getElementById('addProductBtn').classList.toggle('hidden', !isOwner);
            document.getElementById('attendanceForm').classList.toggle('hidden', isOwner);
            document.getElementById('editPricesForm').classList.toggle('hidden', !isOwner);
            document.getElementById('reduceStockForm').classList.toggle('hidden', !isOwner);
            document.getElementById('reduceInventoryStockForm').classList.toggle('hidden', !isOwner);
            document.getElementById('addClientForm').classList.toggle('hidden', !isOwner);
            document.getElementById('addClientBtn').classList.toggle('hidden', !isOwner);
            document.getElementById('dailyReportSection').classList.toggle('hidden', isOwner);
            
            // Sistema de bloqueo para profesores
            if (!isOwner) {
                // Mostrar pantalla de bloqueo que cubre todo
                document.getElementById('teacherLockScreen').classList.remove('hidden');
                
                // Deshabilitar todos los botones de navegación
                document.querySelectorAll('.tab-btn').forEach(btn => {
                    btn.disabled = true;
                    btn.classList.add('opacity-50', 'cursor-not-allowed');
                });
            }
            
            // Configurar fecha por defecto en recaudación
            if (isOwner) {
                document.getElementById('selectedDate').valueAsDate = new Date();
            }
        }

        // Navegación entre pestañas
        function setupTabNavigation() {
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    // Actualizar estilos de botones
                    document.querySelectorAll('.tab-btn').forEach(b => {
                        b.classList.remove('yellow-bg', 'text-black');
                        b.classList.add('border', 'border-gray-600', 'text-gray-300');
                    });
                    btn.classList.remove('border', 'border-gray-600', 'text-gray-300');
                    btn.classList.add('yellow-bg', 'text-black');

                    // Ocultar todos los paneles
                    document.getElementById('teacherLockScreen').classList.add('hidden');
                    document.getElementById('cajaPanel').classList.add('hidden');
                    document.getElementById('asistenciasPanel').classList.add('hidden');
                    document.getElementById('bebidasPanel').classList.add('hidden');
                    document.getElementById('inventarioPanel').classList.add('hidden');
                    document.getElementById('clientesPanel').classList.add('hidden');
                    document.getElementById('empleadosPanel').classList.add('hidden');
                    document.getElementById('usuariosPanel').classList.add('hidden');
                    document.getElementById('recaudacionPanel').classList.add('hidden');

                    // Mostrar panel correspondiente
                    const panelName = btn.id.replace('Tab', 'Panel');
                    document.getElementById(panelName).classList.remove('hidden');

                    // Actualizar datos específicos del panel
                    if (panelName === 'recaudacionPanel') {
                        updateRecaudacionData();
                    }
                });
            });
        }

        // Sistema de ingresos
        document.getElementById('incomeType').addEventListener('change', (e) => {
            // Ocultar todos los campos específicos
            document.getElementById('dailyClassFields').classList.add('hidden');
            document.getElementById('monthlyFeeFields').classList.add('hidden');
            document.getElementById('drinkFields').classList.add('hidden');
            document.getElementById('productFields').classList.add('hidden');
            
            // Mostrar campos según el tipo seleccionado
            const selectedType = e.target.value;
            if (selectedType === 'daily_class') {
                document.getElementById('dailyClassFields').classList.remove('hidden');
            } else if (selectedType === 'monthly_fee') {
                document.getElementById('monthlyFeeFields').classList.remove('hidden');
                populateClientSelect();
            } else if (selectedType === 'drink') {
                document.getElementById('drinkFields').classList.remove('hidden');
                populateDrinkSelect();
            } else if (selectedType === 'product') {
                document.getElementById('productFields').classList.remove('hidden');
                populateProductSelect();
            }
        });

        document.getElementById('incomeForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const incomeType = document.getElementById('incomeType').value;
            const paymentMethod = document.querySelector('input[name="paymentMethod"]:checked').value;
            const alias = document.getElementById('transferAlias').value.trim();
            
            let incomeData = {
                id: Date.now(),
                type: incomeType,
                paymentMethod,
                alias: paymentMethod === 'transferencia' ? alias : null,
                date: new Date().toISOString(),
                processedBy: currentUser.username
            };
            
            if (incomeType === 'daily_class') {
                const amount = parseFloat(document.getElementById('dailyAmount').value);
                if (!amount || amount <= 0) {
                    showMessage('Ingresa un monto válido', true);
                    return;
                }
                incomeData.amount = amount;
                incomeData.description = 'Clase Diaria';
                
            } else if (incomeType === 'monthly_fee') {
                const clientId = document.getElementById('clientSelect').value;
                const amount = parseFloat(document.getElementById('feeAmount').value);
                
                if (!clientId || !amount || amount <= 0) {
                    showMessage('Selecciona un cliente y monto válido', true);
                    return;
                }
                
                const client = clients.find(c => c.id == clientId);
                if (!client) {
                    showMessage('Cliente no encontrado', true);
                    return;
                }
                
                incomeData.amount = amount;
                incomeData.clientId = clientId;
                incomeData.clientName = `${client.firstName} ${client.lastName}`;
                incomeData.description = `Cuota Mensual - ${client.firstName} ${client.lastName}`;
                
                // Actualizar fecha de pago del cliente
                client.lastPaymentDate = new Date().toISOString();
                client.nextDueDate = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000).toISOString(); // +30 días
                
                // Actualizar cliente en Firestore
                await saveToFirestore('clients', client, client.id);
                
            } else if (incomeType === 'drink') {
                const drinkKey = document.getElementById('drinkSelect').value;
                if (!drinkKey || drinks[drinkKey].stock <= 0) {
                    showMessage('Bebida no disponible', true);
                    return;
                }
                
                incomeData.amount = drinks[drinkKey].price;
                incomeData.productName = drinks[drinkKey].name;
                incomeData.description = `Venta - ${drinks[drinkKey].name}`;
                
                // Reducir stock
                drinks[drinkKey].stock -= 1;
                await saveToFirestore('settings', drinks, 'drinks');
                
            } else if (incomeType === 'product') {
                const productId = document.getElementById('productSelect').value;
                const product = products.find(p => p.id == productId);
                
                if (!product) {
                    showMessage('Producto no encontrado', true);
                    return;
                }
                
                incomeData.amount = product.price;
                incomeData.productName = product.name;
                incomeData.description = `Venta - ${product.name}`;
            }
            
            // Guardar ingreso en Firestore
            await saveToFirestore('incomes', incomeData);
            
            document.getElementById('incomeForm').reset();
            document.getElementById('incomeType').dispatchEvent(new Event('change'));
            document.getElementById('transferDetails').classList.add('hidden');
            document.querySelector('input[name="paymentMethod"][value="efectivo"]').checked = true;
            
            showMessage(`✅ Ingreso registrado: $${incomeData.amount.toFixed(2)}`);
        });

        // Sistema de productos
        document.getElementById('addProductBtn').addEventListener('click', () => {
            document.getElementById('addProductModal').classList.remove('hidden');
        });

        document.getElementById('cancelAddProduct').addEventListener('click', () => {
            document.getElementById('addProductModal').classList.add('hidden');
            document.getElementById('addProductForm').reset();
        });

        document.getElementById('addProductForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const name = document.getElementById('productName').value.trim();
            const price = parseFloat(document.getElementById('productPrice').value);
            
            if (name && price >= 0) {
                const newProduct = {
                    id: Date.now(),
                    name,
                    price,
                    type: 'custom',
                    createdAt: new Date().toISOString(),
                    createdBy: currentUser.username
                };
                
                await saveToFirestore('products', newProduct);
                
                document.getElementById('addProductModal').classList.add('hidden');
                document.getElementById('addProductForm').reset();
                showMessage('✅ Producto creado correctamente');
            }
        });

        // Sistema de asistencias
        document.getElementById('addAttendanceForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const name = document.getElementById('clientName').value.trim();
            const lastName = document.getElementById('clientLastName').value.trim();
            
            if (name && lastName) {
                const attendance = {
                    id: Date.now(),
                    clientName: name,
                    clientLastName: lastName,
                    date: new Date().toDateString(),
                    time: new Date().toLocaleTimeString(),
                    registeredBy: currentUser.username
                };
                
                await saveToFirestore('attendances', attendance);
                
                document.getElementById('addAttendanceForm').reset();
                showMessage('✅ Asistencia registrada');
            }
        });

        // Sistema de inventario
        document.getElementById('addInventoryStockForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const inventoryType = document.getElementById('inventoryType').value;
            const quantity = parseInt(document.getElementById('inventoryQuantity').value);
            
            if (inventoryType && quantity > 0) {
                inventory[inventoryType].stock += quantity;
                await saveToFirestore('settings', inventory, 'inventory');
                
                document.getElementById('addInventoryStockForm').reset();
                showMessage(`✅ Stock actualizado: +${quantity} ${inventory[inventoryType].name}`);
            }
        });

        document.getElementById('reduceInventoryStockFormElement').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const inventoryType = document.getElementById('reduceInventoryType').value;
            const quantity = parseInt(document.getElementById('reduceInventoryQuantity').value);
            
            if (inventoryType && quantity > 0) {
                if (inventory[inventoryType].stock >= quantity) {
                    inventory[inventoryType].stock -= quantity;
                    await saveToFirestore('settings', inventory, 'inventory');
                    
                    document.getElementById('reduceInventoryStockFormElement').reset();
                    showMessage(`✅ Stock reducido: -${quantity} ${inventory[inventoryType].name}`);
                } else {
                    showMessage('No hay suficiente stock disponible', true);
                }
            }
        });

        // Sistema de clientes
        document.getElementById('addClientBtn').addEventListener('click', () => {
            document.getElementById('addClientForm').classList.toggle('hidden');
        });

        // Manejo del método de pago en clientes
        document.getElementById('clientPaymentMethod').addEventListener('change', (e) => {
            const aliasDiv = document.getElementById('clientAliasDiv');
            if (e.target.value === 'transferencia') {
                aliasDiv.classList.remove('hidden');
                document.getElementById('clientAlias').required = true;
            } else {
                aliasDiv.classList.add('hidden');
                document.getElementById('clientAlias').required = false;
            }
        });

        // Sistema de turnos para profesores
        document.getElementById('startShiftBtn').addEventListener('click', async () => {
            if (currentUser && currentUser.role === 'Profesor') {
                // Verificar si ya tiene un turno activo hoy
                const today = new Date().toDateString();
                const existingActiveShift = employeeShifts.find(shift => 
                    shift.username === currentUser.username && 
                    shift.date === today && 
                    !shift.endTime
                );
                
                if (existingActiveShift) {
                    // Si ya tiene un turno activo, usar ese
                    currentShift = existingActiveShift;
                    showMessage('⚠️ Ya tienes un turno activo');
                } else {
                    // Crear nuevo turno
                    currentShift = {
                        id: Date.now(),
                        username: currentUser.username,
                        name: currentUser.name || currentUser.username,
                        startTime: new Date().toISOString(),
                        endTime: null,
                        date: today
                    };
                    
                    await saveToFirestore('employeeShifts', currentShift);
                    showMessage('✅ Turno iniciado correctamente');
                }
                
                // Desbloquear funciones completamente
                document.getElementById('teacherLockScreen').classList.add('hidden');
                
                // Rehabilitar todos los botones de navegación
                document.querySelectorAll('.tab-btn').forEach(btn => {
                    btn.disabled = false;
                    btn.classList.remove('opacity-50', 'cursor-not-allowed');
                });
                
                // Mostrar el panel de caja por defecto
                document.getElementById('cajaPanel').classList.remove('hidden');
            }
        });

        // Sistema de usuarios
        document.getElementById('createUserForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const username = document.getElementById('newUsername').value.trim();
            const password = document.getElementById('newPassword').value.trim();
            const name = document.getElementById('teacherName').value.trim();
            
            // Verificar si el usuario ya existe
            const existingUser = getTeacherCredentials().find(u => u.username === username);
            if (existingUser) {
                showMessage('El nombre de usuario ya existe', true);
                return;
            }
            
            const newUser = {
                id: Date.now(),
                username,
                password,
                name,
                role: 'Profesor',
                icon: '🏃‍♂️',
                createdAt: new Date().toISOString(),
                createdBy: currentUser.username
            };
            
            await saveToFirestore('teacherUsers', newUser);
            
            document.getElementById('createUserForm').reset();
            showMessage('✅ Usuario creado correctamente');
        });

        document.getElementById('addClientFormElement').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const firstName = document.getElementById('clientFirstName').value.trim();
            const lastName = document.getElementById('clientLastNameDB').value.trim();
            const phone = document.getElementById('clientPhone').value.trim();
            const amount = parseFloat(document.getElementById('clientAmount').value);
            const paymentDate = document.getElementById('clientPaymentDate').value;
            const paymentMethod = document.getElementById('clientPaymentMethod').value;
            const alias = document.getElementById('clientAlias').value.trim();
            
            if (firstName && lastName && amount >= 0 && paymentDate && paymentMethod) {
                // Calcular fecha de vencimiento (30 días después del pago)
                const paymentDateObj = new Date(paymentDate);
                const dueDate = new Date(paymentDateObj.getTime() + 30 * 24 * 60 * 60 * 1000);
                
                const newClient = {
                    id: Date.now(),
                    firstName,
                    lastName,
                    phone,
                    amount,
                    paymentDate: paymentDateObj.toISOString(),
                    dueDate: dueDate.toISOString(),
                    nextDueDate: dueDate.toISOString(),
                    paymentMethod,
                    alias: paymentMethod === 'transferencia' ? alias : null,
                    status: 'active',
                    createdAt: new Date().toISOString(),
                    createdBy: currentUser.username
                };
                
                await saveToFirestore('clients', newClient);
                
                document.getElementById('addClientFormElement').reset();
                document.getElementById('clientAliasDiv').classList.add('hidden');
                document.getElementById('addClientForm').classList.add('hidden');
                showMessage('✅ Cliente agregado correctamente');
            }
        });

        // Sistema de bebidas
        document.getElementById('addStockForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const drinkType = document.getElementById('drinkType').value;
            const quantity = parseInt(document.getElementById('stockQuantity').value);
            
            if (drinkType && quantity > 0) {
                drinks[drinkType].stock += quantity;
                await saveToFirestore('settings', drinks, 'drinks');
                
                document.getElementById('addStockForm').reset();
                showMessage(`✅ Stock actualizado: +${quantity} ${drinks[drinkType].name}`);
            }
        });

        document.getElementById('reduceStockFormElement').addEventListener('submit', async (e) => {
            e.preventDefault();
            
            const drinkType = document.getElementById('reducedrinkType').value;
            const quantity = parseInt(document.getElementById('reduceQuantity').value);
            
            if (drinkType && quantity > 0) {
                if (drinks[drinkType].stock >= quantity) {
                    drinks[drinkType].stock -= quantity;
                    await saveToFirestore('settings', drinks, 'drinks');
                    
                    document.getElementById('reduceStockFormElement').reset();
                    showMessage(`✅ Stock reducido: -${quantity} ${drinks[drinkType].name}`);
                } else {
                    showMessage('No hay suficiente stock disponible', true);
                }
            }
        });

        // Manejo del método de pago
        document.querySelectorAll('input[name="paymentMethod"]').forEach(radio => {
            radio.addEventListener('change', (e) => {
                const transferDetails = document.getElementById('transferDetails');
                if (e.target.value === 'transferencia') {
                    transferDetails.classList.remove('hidden');
                } else {
                    transferDetails.classList.add('hidden');
                }
            });
        });

        // Sistema de reporte diario
        document.getElementById('generateReportBtn').addEventListener('click', () => {
            generateDailyReport();
            document.getElementById('dailyReportModal').classList.remove('hidden');
        });

        document.getElementById('closeDailyReport').addEventListener('click', () => {
            document.getElementById('dailyReportModal').classList.add('hidden');
        });

        document.getElementById('closeDailyReportBtn').addEventListener('click', () => {
            document.getElementById('dailyReportModal').classList.add('hidden');
        });

        document.getElementById('copyReportBtn').addEventListener('click', () => {
            const reportContent = document.getElementById('reportContent');
            reportContent.select();
            document.execCommand('copy');
            showMessage('📋 Reporte copiado al portapapeles');
        });

        // Funciones de renderizado
        function renderAllData() {
            renderProducts();
            renderTodayIncomes();
            renderAttendances();
            renderDrinkStock();
            renderInventoryStock();
            renderClients();
            renderPriceEditor();
            renderUsers();
            renderEmployeeShifts();
            updateRecaudacionData();
        }

        function renderProducts() {
            const container = document.getElementById('productsList');
            
            // Combinar productos personalizados y bebidas disponibles
            const availableProducts = [...products];
            
            // Agregar bebidas con stock y precio > 0
            Object.entries(drinks).forEach(([key, drink]) => {
                if (drink.stock > 0 && drink.price > 0) {
                    availableProducts.push({
                        id: Date.now() + Math.random(),
                        name: drink.name,
                        price: drink.price,
                        type: 'drink',
                        drinkKey: key,
                        stock: drink.stock,
                        icon: drink.icon
                    });
                }
            });
            
            if (availableProducts.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-4">
                        <div class="text-3xl mb-2">📦</div>
                        <p class="text-gray-400 text-sm">No hay productos disponibles</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = availableProducts.map(product => `
                <div class="flex justify-between items-center p-3 bg-gray-800 rounded-lg hover:bg-gray-750 transition-colors">
                    <div class="flex items-center space-x-2">
                        ${product.icon ? `<span class="text-lg">${product.icon}</span>` : ''}
                        <div>
                            <span class="text-white font-medium">${product.name}</span>
                            <p class="text-sm text-gray-400">$${product.price.toFixed(2)} ${product.stock ? `(Stock: ${product.stock})` : ''}</p>
                        </div>
                    </div>
                    <div class="flex space-x-2">
                        ${product.type !== 'drink' && currentUser.role === 'Dueño' ? `
                            <button onclick="deleteProduct('${product.id}')" class="px-2 py-1 bg-red-600 text-white rounded text-sm hover:bg-red-700 transition-colors">
                                🗑️
                            </button>
                        ` : ''}
                    </div>
                </div>
            `).join('');
        }

        function renderTodayIncomes() {
            const container = document.getElementById('todayIncomes');
            const totalElement = document.getElementById('todayIncomeTotal');
            
            const today = new Date().toDateString();
            const todayIncomes = incomes.filter(income => new Date(income.date).toDateString() === today);
            
            const total = todayIncomes.reduce((sum, income) => sum + income.amount, 0);
            totalElement.textContent = `$${total.toFixed(2)}`;
            
            if (todayIncomes.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-6">
                        <div class="text-3xl mb-2">💰</div>
                        <p class="text-gray-400 text-sm">No hay ingresos registrados hoy</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = todayIncomes.slice(-10).reverse().map(income => `
                <div class="p-3 bg-gray-800 rounded-lg border-l-4 border-green-500">
                    <div class="flex justify-between items-center">
                        <div>
                            <span class="text-white font-medium">${income.description}</span>
                            <p class="text-xs text-gray-400">${new Date(income.date).toLocaleTimeString()}</p>
                            <p class="text-xs text-gray-400">Por: ${income.processedBy}</p>
                        </div>
                        <div class="text-right">
                            <span class="text-green-400 font-medium">$${income.amount.toFixed(2)}</span>
                            <p class="text-xs text-gray-400">
                                ${income.paymentMethod === 'efectivo' ? '💵 Efectivo' : '🏦 Transferencia'}
                                ${income.alias ? ` (${income.alias})` : ''}
                            </p>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function renderAttendances() {
            const container = document.getElementById('todayAttendances');
            const countElement = document.getElementById('todayCount');
            
            const today = new Date().toDateString();
            const todayAttendances = attendances.filter(a => a.date === today);
            
            countElement.innerHTML = `Total: <span class="text-green-400 font-medium">${todayAttendances.length}</span>`;
            
            if (todayAttendances.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8">
                        <div class="text-4xl mb-2">📋</div>
                        <p class="text-gray-400 text-sm">No hay asistencias registradas hoy</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = todayAttendances.map((attendance, index) => `
                <div class="p-3 bg-gray-800 rounded-lg border-l-4 border-green-500">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center space-x-3">
                            <div class="w-8 h-8 bg-green-600 rounded-full flex items-center justify-center text-white text-sm font-bold">
                                ${index + 1}
                            </div>
                            <div>
                                <span class="text-white font-medium">${attendance.clientName} ${attendance.clientLastName}</span>
                                <p class="text-xs text-gray-400">Por: ${attendance.registeredBy}</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="text-green-400 text-sm font-medium">${attendance.time}</span>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function renderDrinkStock() {
            const container = document.getElementById('drinkStock');
            
            container.innerHTML = Object.entries(drinks).map(([key, drink]) => `
                <div class="p-3 bg-gray-800 rounded-lg border-l-4 ${drink.stock > 0 ? 'border-green-500' : 'border-red-500'}">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center space-x-3">
                            <span class="text-2xl">${drink.icon}</span>
                            <div>
                                <span class="text-white font-medium">${drink.name}</span>
                                <p class="text-xs text-gray-400">Precio: $${drink.price.toFixed(2)}</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <div class="text-lg font-bold ${drink.stock > 0 ? 'text-green-400' : 'text-red-400'}">
                                ${drink.stock}
                            </div>
                            <div class="text-xs text-gray-400">unidades</div>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function renderInventoryStock() {
            const container = document.getElementById('inventoryStock');
            
            container.innerHTML = Object.entries(inventory).map(([key, item]) => `
                <div class="p-3 bg-gray-800 rounded-lg border-l-4 ${item.stock > 0 ? 'border-green-500' : 'border-red-500'}">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center space-x-3">
                            <span class="text-2xl">${item.icon}</span>
                            <div>
                                <span class="text-white font-medium">${item.name}</span>
                                <p class="text-xs text-gray-400">Inventario general</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <div class="text-lg font-bold ${item.stock > 0 ? 'text-green-400' : 'text-red-400'}">
                                ${item.stock}
                            </div>
                            <div class="text-xs text-gray-400">unidades</div>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function renderClients() {
            const container = document.getElementById('clientsList');
            
            if (clients.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8">
                        <div class="text-4xl mb-2">👥</div>
                        <p class="text-gray-400 text-sm">No hay clientes registrados</p>
                        <p class="text-gray-500 text-xs mt-2">Los dueños pueden agregar clientes usando el botón "Agregar"</p>
                    </div>
                `;
                updateClientsSummary();
                return;
            }

            // Calcular estado de cada cliente
            const today = new Date();
            const clientsWithStatus = clients.map(client => {
                const dueDate = new Date(client.nextDueDate || client.dueDate);
                const diffTime = dueDate - today;
                const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
                
                let status, statusColor, statusIcon;
                if (diffDays < 0) {
                    status = 'Vencida';
                    statusColor = 'text-red-400';
                    statusIcon = '❌';
                } else if (diffDays <= 3) {
                    status = 'Por vencer';
                    statusColor = 'text-yellow-400';
                    statusIcon = '⚠️';
                } else {
                    status = 'Al día';
                    statusColor = 'text-green-400';
                    statusIcon = '✅';
                }
                
                return { ...client, status, statusColor, statusIcon, daysLeft: diffDays };
            });

            container.innerHTML = clientsWithStatus.map(client => `
                <div class="p-3 bg-gray-800 rounded-lg border-l-4 ${client.statusColor.includes('red') ? 'border-red-500' : client.statusColor.includes('yellow') ? 'border-yellow-500' : 'border-green-500'}">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center space-x-3">
                            <span class="text-lg">${client.statusIcon}</span>
                            <div>
                                <span class="text-white font-medium">${client.firstName} ${client.lastName}</span>
                                <p class="text-xs text-gray-400">Cuota: $${client.amount}</p>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="text-sm font-medium ${client.statusColor}">${client.status}</span>
                            ${client.daysLeft >= 0 ? `<p class="text-xs text-gray-500">${client.daysLeft} días</p>` : `<p class="text-xs text-red-400">${Math.abs(client.daysLeft)} días vencida</p>`}
                        </div>
                    </div>
                </div>
            `).join('');

            updateClientsSummary();
        }

        function updateClientsSummary() {
            const today = new Date();
            let paid = 0, expiring = 0, overdue = 0;
            
            clients.forEach(client => {
                const dueDate = new Date(client.nextDueDate || client.dueDate);
                const diffTime = dueDate - today;
                const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
                
                if (diffDays < 0) {
                    overdue++;
                } else if (diffDays <= 3) {
                    expiring++;
                } else {
                    paid++;
                }
            });
            
            document.getElementById('clientsPaid').textContent = paid;
            document.getElementById('clientsExpiring').textContent = expiring;
            document.getElementById('clientsOverdue').textContent = overdue;
        }

        function renderPriceEditor() {
            const container = document.getElementById('priceEditList');
            if (!container) return;
            
            container.innerHTML = Object.entries(drinks).map(([key, drink]) => `
                <div class="flex justify-between items-center p-3 bg-gray-700 rounded-lg">
                    <div class="flex items-center space-x-3">
                        <span class="text-lg">${drink.icon}</span>
                        <span class="text-white font-medium">${drink.name}</span>
                    </div>
                    <div class="flex items-center space-x-2">
                        <span class="text-gray-400 text-sm">$</span>
                        <input 
                            type="number" 
                            value="${drink.price}" 
                            step="0.01" 
                            min="0"
                            class="w-20 px-2 py-1 bg-gray-600 border border-gray-500 rounded text-white text-sm focus:outline-none focus:ring-2 focus:ring-yellow-500"
                            onchange="updateDrinkPrice('${key}', this.value)"
                        >
                    </div>
                </div>
            `).join('');
        }

        // Recaudación
        document.querySelectorAll('.period-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.period-btn').forEach(b => {
                    b.classList.remove('yellow-bg', 'text-black');
                    b.classList.add('border', 'border-gray-600', 'text-gray-300');
                });
                btn.classList.remove('border', 'border-gray-600', 'text-gray-300');
                btn.classList.add('yellow-bg', 'text-black');
                
                updateRecaudacionData();
            });
        });

        document.getElementById('selectedDate').addEventListener('change', updateRecaudacionData);

        function updateRecaudacionData() {
            const selectedDate = new Date(document.getElementById('selectedDate').value);
            const activePeriod = document.querySelector('.period-btn.yellow-bg').id;
            
            let filteredIncomes = [];
            
            if (activePeriod === 'dailyBtn') {
                filteredIncomes = incomes.filter(income => {
                    const incomeDate = new Date(income.date);
                    return incomeDate.toDateString() === selectedDate.toDateString();
                });
            } else if (activePeriod === 'weeklyBtn') {
                const startOfWeek = new Date(selectedDate);
                startOfWeek.setDate(selectedDate.getDate() - selectedDate.getDay());
                const endOfWeek = new Date(startOfWeek);
                endOfWeek.setDate(startOfWeek.getDate() + 6);
                
                filteredIncomes = incomes.filter(income => {
                    const incomeDate = new Date(income.date);
                    return incomeDate >= startOfWeek && incomeDate <= endOfWeek;
                });
            } else if (activePeriod === 'monthlyBtn') {
                filteredIncomes = incomes.filter(income => {
                    const incomeDate = new Date(income.date);
                    return incomeDate.getMonth() === selectedDate.getMonth() && 
                           incomeDate.getFullYear() === selectedDate.getFullYear();
                });
            }
            
            // Calcular totales
            let totalIncome = 0;
            let incomeEffective = 0;
            let incomeTransfer = 0;
            
            filteredIncomes.forEach(income => {
                totalIncome += income.amount;
                if (income.paymentMethod === 'efectivo') {
                    incomeEffective += income.amount;
                } else {
                    incomeTransfer += income.amount;
                }
            });
            
            // Actualizar UI
            document.getElementById('totalIncome').textContent = `$${totalIncome.toFixed(2)}`;
            document.getElementById('incomeEffective').textContent = `$${incomeEffective.toFixed(2)}`;
            document.getElementById('incomeTransfer').textContent = `$${incomeTransfer.toFixed(2)}`;
            document.getElementById('totalTransactions').textContent = filteredIncomes.length;
            
            // Renderizar lista de transacciones
            const container = document.getElementById('transactionsList');
            if (filteredIncomes.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8">
                        <div class="text-4xl mb-2">📊</div>
                        <p class="text-gray-400 text-sm">No hay transacciones en este período</p>
                    </div>
                `;
                return;
            }
            
            container.innerHTML = filteredIncomes.slice(-10).reverse().map(income => `
                <div class="p-3 bg-gray-800 rounded-lg">
                    <div class="flex justify-between items-center">
                        <div>
                            <span class="text-white text-sm font-medium">${income.description}</span>
                            <p class="text-xs text-gray-400">${new Date(income.date).toLocaleString()}</p>
                            <p class="text-xs text-gray-400">Por: ${income.processedBy}</p>
                        </div>
                        <div class="text-right">
                            <span class="text-green-400 font-medium">$${income.amount.toFixed(2)}</span>
                            <p class="text-xs text-gray-400">
                                ${income.paymentMethod === 'efectivo' ? '💵 Efectivo' : '🏦 Transferencia'}
                                ${income.alias ? ` (${income.alias})` : ''}
                            </p>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function renderUsers() {
            const container = document.getElementById('usersList');
            const allTeachers = getTeacherCredentials();
            
            container.innerHTML = allTeachers.map(teacher => `
                <div class="p-3 bg-gray-800 rounded-lg border-l-4 border-blue-500">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center space-x-3">
                            <span class="text-lg">${teacher.icon}</span>
                            <div>
                                <span class="text-white font-medium">${teacher.name || teacher.username}</span>
                                <p class="text-xs text-gray-400">Usuario: ${teacher.username}</p>
                                ${teacher.username === 'Profesdelgym' ? '<p class="text-xs text-yellow-400">Usuario de prueba</p>' : ''}
                            </div>
                        </div>
                        <div class="text-right">
                            ${teacher.username !== 'Profesdelgym' ? `
                                <button onclick="deleteUser('${teacher.username}')" class="px-2 py-1 bg-red-600 text-white rounded text-xs hover:bg-red-700 transition-colors">
                                    🗑️ Eliminar
                                </button>
                            ` : '<span class="text-xs text-gray-500">Protegido</span>'}
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function renderEmployeeShifts() {
            const container = document.getElementById('employeeShiftsList');
            const today = new Date().toDateString();
            const todayShifts = employeeShifts.filter(shift => shift.date === today);
            
            // Actualizar contadores
            const activeShifts = todayShifts.filter(shift => !shift.endTime).length;
            document.getElementById('employeesActive').textContent = activeShifts;
            document.getElementById('employeesTotal').textContent = getTeacherCredentials().length;
            
            if (todayShifts.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8">
                        <div class="text-4xl mb-2">👨‍💼</div>
                        <p class="text-gray-400 text-sm">No hay registros de turnos</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = todayShifts.slice(-10).reverse().map(shift => `
                <div class="p-3 bg-gray-800 rounded-lg border-l-4 ${shift.endTime ? 'border-gray-500' : 'border-green-500'}">
                    <div class="flex justify-between items-center">
                        <div class="flex items-center space-x-3">
                            <span class="text-lg">${shift.endTime ? '⏰' : '🟢'}</span>
                            <div>
                                <span class="text-white font-medium">${shift.name}</span>
                                <p class="text-xs text-gray-400">Entrada: ${new Date(shift.startTime).toLocaleTimeString()}</p>
                                ${shift.endTime ? `<p class="text-xs text-gray-400">Salida: ${new Date(shift.endTime).toLocaleTimeString()}</p>` : ''}
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="text-sm font-medium ${shift.endTime ? 'text-gray-400' : 'text-green-400'}">
                                ${shift.endTime ? 'Finalizado' : 'En turno'}
                            </span>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Funciones auxiliares para poblar selectores
        function populateClientSelect() {
            const select = document.getElementById('clientSelect');
            select.innerHTML = '<option value="">Seleccionar cliente</option>';
            
            clients.forEach(client => {
                const option = document.createElement('option');
                option.value = client.id;
                option.textContent = `${client.firstName} ${client.lastName}`;
                select.appendChild(option);
            });
        }

        function populateDrinkSelect() {
            const select = document.getElementById('drinkSelect');
            select.innerHTML = '<option value="">Seleccionar bebida</option>';
            
            Object.entries(drinks).forEach(([key, drink]) => {
                if (drink.stock > 0 && drink.price > 0) {
                    const option = document.createElement('option');
                    option.value = key;
                    option.textContent = `${drink.icon} ${drink.name} - $${drink.price.toFixed(2)} (Stock: ${drink.stock})`;
                    select.appendChild(option);
                }
            });
        }

        function populateProductSelect() {
            const select = document.getElementById('productSelect');
            select.innerHTML = '<option value="">Seleccionar producto</option>';
            
            products.forEach(product => {
                const option = document.createElement('option');
                option.value = product.id;
                option.textContent = `${product.name} - $${product.price.toFixed(2)}`;
                select.appendChild(option);
            });
        }

        function generateDailyReport() {
            const today = new Date();
            const todayStr = today.toDateString();
            
            // Obtener datos del día
            const todayIncomes = incomes.filter(income => new Date(income.date).toDateString() === todayStr);
            const todayAttendances = attendances.filter(a => a.date === todayStr);
            const todayShifts = employeeShifts.filter(shift => shift.date === todayStr);
            const newClients = clients.filter(client => new Date(client.createdAt).toDateString() === todayStr);
            const monthlyFeesPaid = todayIncomes.filter(income => income.type === 'monthly_fee');
            
            // Calcular totales
            const totalIncome = todayIncomes.reduce((sum, income) => sum + income.amount, 0);
            const effectiveIncome = todayIncomes.filter(i => i.paymentMethod === 'efectivo').reduce((sum, i) => sum + i.amount, 0);
            const transferIncome = todayIncomes.filter(i => i.paymentMethod === 'transferencia').reduce((sum, i) => sum + i.amount, 0);
            
            // Información del turno
            const activeShift = todayShifts.find(shift => !shift.endTime);
            const shiftStart = activeShift ? new Date(activeShift.startTime).toLocaleTimeString() : 'No iniciado';
            const employeeName = activeShift ? activeShift.name : currentUser?.name || currentUser?.username || 'N/A';
            
            // Generar reporte
            let report = `📋 REPORTE DIARIO - LYON GYM\n`;
            report += `📅 Fecha: ${today.toLocaleDateString()}\n`;
            report += `👨‍💼 Empleado: ${employeeName}\n`;
            report += `⏰ Inicio de turno: ${shiftStart}\n\n`;
            
            report += `💰 RESUMEN FINANCIERO\n`;
            report += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n`;
            report += `💵 Total del día: $${totalIncome.toFixed(2)}\n`;
            report += `💵 Efectivo: $${effectiveIncome.toFixed(2)}\n`;
            report += `🏦 Transferencias: $${transferIncome.toFixed(2)}\n`;
            report += `📊 Total transacciones: ${todayIncomes.length}\n\n`;
            
            report += `📈 DESGLOSE DE INGRESOS\n`;
            report += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n`;
            
            // Agrupar ingresos por tipo
            const incomesByType = {
                'daily_class': { name: '🏃‍♂️ Clases Diarias', items: [], total: 0 },
                'monthly_fee': { name: '📅 Cuotas Mensuales', items: [], total: 0 },
                'drink': { name: '🥤 Bebidas', items: [], total: 0 },
                'product': { name: '📦 Productos', items: [], total: 0 }
            };
            
            todayIncomes.forEach(income => {
                if (incomesByType[income.type]) {
                    incomesByType[income.type].items.push(income);
                    incomesByType[income.type].total += income.amount;
                }
            });
            
            Object.values(incomesByType).forEach(category => {
                if (category.items.length > 0) {
                    report += `${category.name}: ${category.items.length} ventas - $${category.total.toFixed(2)}\n`;
                }
            });
            
            if (todayIncomes.length === 0) {
                report += `Sin ingresos registrados\n`;
            }
            
            report += `\n🥤 BEBIDAS\n`;
            report += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n`;
            
            // Obtener ventas de bebidas del día
            const drinkSales = todayIncomes.filter(income => income.type === 'drink');
            const drinkSalesCount = {};
            
            // Contar ventas por tipo de bebida
            drinkSales.forEach(sale => {
                const drinkName = sale.productName;
                drinkSalesCount[drinkName] = (drinkSalesCount[drinkName] || 0) + 1;
            });
            
            if (Object.keys(drinkSalesCount).length > 0) {
                report += `📊 Bebidas vendidas:\n`;
                Object.entries(drinkSalesCount).forEach(([drinkName, count]) => {
                    report += `   • ${drinkName}: ${count} unidades\n`;
                });
                report += `💰 Total ventas bebidas: $${drinkSales.reduce((sum, sale) => sum + sale.amount, 0).toFixed(2)}\n\n`;
            } else {
                report += `Sin ventas de bebidas registradas\n\n`;
            }
            
            report += `📦 Stock actual de bebidas:\n`;
            Object.values(drinks).forEach(drink => {
                const status = drink.stock === 0 ? '❌' : drink.stock <= 5 ? '⚠️' : '✅';
                report += `   ${status} ${drink.name}: ${drink.stock} unidades\n`;
            });
            
            report += `\n👥 CLIENTES\n`;
            report += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n`;
            report += `✅ Asistencias del día: ${todayAttendances.length}\n`;
            report += `➕ Nuevos clientes: ${newClients.length}\n`;
            report += `💳 Cuotas pagadas: ${monthlyFeesPaid.length}\n\n`;
            
            if (todayAttendances.length > 0) {
                report += `📋 LISTA DE ASISTENCIAS\n`;
                report += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n`;
                todayAttendances.forEach((attendance, index) => {
                    report += `${index + 1}. ${attendance.clientName} ${attendance.clientLastName} - ${attendance.time}\n`;
                });
                report += `\n`;
            }
            
            if (newClients.length > 0) {
                report += `👥 NUEVOS CLIENTES\n`;
                report += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n`;
                newClients.forEach((client, index) => {
                    report += `${index + 1}. ${client.firstName} ${client.lastName} - Cuota: $${client.amount}\n`;
                });
                report += `\n`;
            }
            
            if (monthlyFeesPaid.length > 0) {
                report += `💳 CUOTAS PAGADAS\n`;
                report += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n`;
                monthlyFeesPaid.forEach((payment, index) => {
                    const time = new Date(payment.date).toLocaleTimeString();
                    report += `${index + 1}. ${payment.clientName} - $${payment.amount.toFixed(2)} - ${time}\n`;
                });
                report += `\n`;
            }
            
            report += `📊 RESUMEN FINAL\n`;
            report += `━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n`;
            report += `💰 Ingresos totales: $${totalIncome.toFixed(2)}\n`;
            report += `⏰ Generado: ${new Date().toLocaleString()}\n`;
            
            document.getElementById('reportContent').value = report;
        }

        // Funciones globales

        window.deleteProduct = async function(productId) {
            const modal = document.createElement('div');
            modal.className = 'fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50';
            modal.innerHTML = `
                <div class="bg-gray-800 rounded-lg p-6 max-w-sm w-full mx-4 border border-gray-600">
                    <div class="text-center mb-4">
                        <div class="text-4xl mb-2">🗑️</div>
                        <h3 class="text-lg font-bold text-white">Eliminar Producto</h3>
                        <p class="text-gray-300 mt-2">¿Estás seguro de eliminar este producto?</p>
                    </div>
                    <div class="flex space-x-3">
                        <button id="cancelDelete" class="flex-1 px-4 py-2 border border-gray-600 rounded-lg text-gray-300 hover:bg-gray-700 transition-colors">
                            Cancelar
                        </button>
                        <button id="confirmDelete" class="flex-1 px-4 py-2 bg-red-600 text-white rounded-lg hover:bg-red-700 transition-colors font-medium">
                            Eliminar
                        </button>
                    </div>
                </div>
            `;
            
            document.body.appendChild(modal);
            
            modal.querySelector('#cancelDelete').addEventListener('click', () => {
                document.body.removeChild(modal);
            });
            
            modal.querySelector('#confirmDelete').addEventListener('click', async () => {
                try {
                    await db.collection('products').doc(productId).delete();
                    showMessage('🗑️ Producto eliminado');
                } catch (error) {
                    console.error('Error deleting product:', error);
                    showMessage('Error al eliminar producto', true);
                }
                document.body.removeChild(modal);
            });
        };

        window.updateDrinkPrice = async function(drinkKey, newPrice) {
            drinks[drinkKey].price = parseFloat(newPrice) || 0;
            await saveToFirestore('settings', drinks, 'drinks');
            showMessage(`✅ Precio actualizado: ${drinks[drinkKey].name}`);
        };

        window.deleteUser = async function(username) {
            if (username === 'Profesdelgym') {
                showMessage('No se puede eliminar el usuario de prueba', true);
                return;
            }
            
            const modal = document.createElement('div');
            modal.className = 'fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50';
            modal.innerHTML = `
                <div class="bg-gray-800 rounded-lg p-6 max-w-sm w-full mx-4 border border-gray-600">
                    <div class="text-center mb-4">
                        <div class="text-4xl mb-2">⚠️</div>
                        <h3 class="text-lg font-bold text-white">Eliminar Usuario</h3>
                        <p class="text-gray-300 mt-2">¿Estás seguro de eliminar este usuario?</p>
                        <p class="text-red-400 text-sm mt-1">Esta acción no se puede deshacer</p>
                    </div>
                    <div class="flex space-x-3">
                        <button id="cancelDeleteUser" class="flex-1 px-4 py-2 border border-gray-600 rounded-lg text-gray-300 hover:bg-gray-700 transition-colors">
                            Cancelar
                        </button>
                        <button id="confirmDeleteUser" class="flex-1 px-4 py-2 bg-red-600 text-white rounded-lg hover:bg-red-700 transition-colors font-medium">
                            Eliminar
                        </button>
                    </div>
                </div>
            `;
            
            document.body.appendChild(modal);
            
            modal.querySelector('#cancelDeleteUser').addEventListener('click', () => {
                document.body.removeChild(modal);
            });
            
            modal.querySelector('#confirmDeleteUser').addEventListener('click', async () => {
                try {
                    const userToDelete = teacherUsers.find(user => user.username === username);
                    if (userToDelete && userToDelete.id) {
                        await db.collection('teacherUsers').doc(userToDelete.id).delete();
                        showMessage('🗑️ Usuario eliminado correctamente');
                    }
                } catch (error) {
                    console.error('Error deleting user:', error);
                    showMessage('Error al eliminar usuario', true);
                }
                document.body.removeChild(modal);
            });
        };

        // Logout
        document.getElementById('logoutBtn').addEventListener('click', async () => {
            // Si es un profesor con turno activo, registrar salida
            if (currentUser && currentUser.role === 'Profesor' && currentShift && !currentShift.endTime) {
                currentShift.endTime = new Date().toISOString();
                
                try {
                    await saveToFirestore('employeeShifts', currentShift, currentShift.id);
                    showMessage('⏰ Turno finalizado automáticamente');
                } catch (error) {
                    console.error('Error ending shift:', error);
                }
            }
            
            currentUser = null;
            currentShift = null;
            
            systemPanel.classList.add('hidden');
            loginSection.classList.remove('hidden');
            
            document.getElementById('loginForm').reset();
            updateUserTypeSelection();
            
            showMessage('👋 Sesión cerrada correctamente');
        });

        // Cargar datos al iniciar
        loadData();
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'996658b0d28f1fe4',t:'MTc2MTc3OTQyOC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
