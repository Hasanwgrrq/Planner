import 'package:flutter/material.dart';

void main() {
  runApp(const DeliveryRiderApp());
}

// ============================================================================
// 1. DATA MODELS & ENUMS
// ============================================================================

enum OrderStatus {
  readyForPickup,
  outForDelivery,
  delivered,
}

enum PaymentMethod {
  cashOnDelivery,
  paidOnline,
}

class OrderItem {
  final String name;
  final int quantity;
  final double price;

  const OrderItem({
    required this.name,
    required this.quantity,
    required this.price,
  });
}

class DeliveryOrder {
  final String id;
  final String restaurantName;
  final String restaurantAddress;
  final String customerName;
  final String customerPhone;
  final String customerAddress;
  final String deliveryInstructions;
  final double distanceKm;
  final int estimatedMinutes;
  final double deliveryFee;
  final PaymentMethod paymentMethod;
  final List<OrderItem> items;
  OrderStatus status;

  DeliveryOrder({
    required this.id,
    required this.restaurantName,
    required this.restaurantAddress,
    required this.customerName,
    required this.customerPhone,
    required this.customerAddress,
    required this.deliveryInstructions,
    required this.distanceKm,
    required this.estimatedMinutes,
    required this.deliveryFee,
    required this.paymentMethod,
    required this.items,
    this.status = OrderStatus.readyForPickup,
  });

  double get subtotal =>
      items.fold(0, (sum, item) => sum + (item.price * item.quantity));

  double get totalCollectableAmount =>
      paymentMethod == PaymentMethod.cashOnDelivery
          ? subtotal + deliveryFee
          : 0.0;
}

// ============================================================================
// 2. MAIN APP CONFIGURATION
// ============================================================================

class DeliveryRiderApp extends StatelessWidget {
  const DeliveryRiderApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'SwiftRider - Restaurant Delivery',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.deepOrange,
          brightness: Brightness.light,
        ),
        useMaterial3: true,
        cardTheme: CardThemeData(
          elevation: 2,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(16),
          ),
        ),
      ),
      home: const RiderMainShell(),
    );
  }
}

// ============================================================================
// 3. MAIN NAVIGATION SHELL (TABS, ONLINE STATUS & STATE MANAGEMENT)
// ============================================================================

class RiderMainShell extends StatefulWidget {
  const RiderMainShell({super.key});

  @override
  State<RiderMainShell> createState() => _RiderMainShellState();
}

class _RiderMainShellState extends State<RiderMainShell> {
  int _selectedIndex = 0;
  bool _isOnline = true;
  double _walletBalance = 1450.0; // Starting cash collected

  // Mock database of orders
  final List<DeliveryOrder> _orders = [
    DeliveryOrder(
      id: '#ORD-8841',
      restaurantName: 'Smash & Grill Burgers',
      restaurantAddress: 'MM Alam Road, Block B2, Gulberg III',
      customerName: 'Bilal Ahmed',
      customerPhone: '+92 300 1234567',
      customerAddress: 'House 42-A, Street 5, Cavalry Ground',
      deliveryInstructions: 'Call upon arrival at the main gate. Do not ring bell.',
      distanceKm: 3.4,
      estimatedMinutes: 14,
      deliveryFee: 180.0,
      paymentMethod: PaymentMethod.cashOnDelivery,
      status: OrderStatus.readyForPickup,
      items: const [
        OrderItem(name: 'Double Jalapeño Smash Burger', quantity: 2, price: 950),
        OrderItem(name: 'Loaded Curly Fries', quantity: 1, price: 450),
        OrderItem(name: 'Mint Margarita', quantity: 2, price: 250),
      ],
    ),
    DeliveryOrder(
      id: '#ORD-8842',
      restaurantName: 'Spice Bazaar Desi Kitchen',
      restaurantAddress: 'Y-Block Commercial, DHA Phase 3',
      customerName: 'Ayesha Tariq',
      customerPhone: '+92 321 9876543',
      customerAddress: 'Apartment 4B, Askari 11, Sector B',
      deliveryInstructions: 'Leave with security guard at Tower B reception.',
      distanceKm: 5.8,
      estimatedMinutes: 22,
      deliveryFee: 240.0,
      paymentMethod: PaymentMethod.paidOnline,
      status: OrderStatus.outForDelivery,
      items: const [
        OrderItem(name: 'Chicken Makhni Handi (Half)', quantity: 1, price: 1350),
        OrderItem(name: 'Garlic Naan', quantity: 4, price: 90),
        OrderItem(name: 'Raita & Fresh Salad', quantity: 1, price: 150),
      ],
    ),
    DeliveryOrder(
      id: '#ORD-8839',
      restaurantName: 'Crust & Crumb Pizzeria',
      restaurantAddress: 'Main Boulevard, Johar Town',
      customerName: 'Usman Zafar',
      customerPhone: '+92 333 4567890',
      customerAddress: 'House 119, Block G1, Johar Town',
      deliveryInstructions: 'Extra chili flakes and oregano packets please.',
      distanceKm: 2.1,
      estimatedMinutes: 10,
      deliveryFee: 150.0,
      paymentMethod: PaymentMethod.cashOnDelivery,
      status: OrderStatus.delivered,
      items: const [
        OrderItem(name: 'Large Crown Crust Pizza', quantity: 1, price: 2100),
      ],
    ),
  ];

  void _advanceOrderStatus(DeliveryOrder order) {
    setState(() {
      if (order.status == OrderStatus.readyForPickup) {
        order.status = OrderStatus.outForDelivery;
        _showSnackBar('Order ${order.id} picked up! Head to customer.');
      } else if (order.status == OrderStatus.outForDelivery) {
        order.status = OrderStatus.delivered;
        if (order.paymentMethod == PaymentMethod.cashOnDelivery) {
          _walletBalance += order.totalCollectableAmount;
        }
        _showSnackBar('Order ${order.id} delivered! Great job.');
      }
    });
  }

  void _showSnackBar(String message) {
    ScaffoldMessenger.of(context).hideCurrentSnackBar();
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text(message),
        behavior: SnackBarBehavior.floating,
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(10)),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    final activeOrders =
        _orders.where((o) => o.status != OrderStatus.delivered).toList();
    final completedOrders =
        _orders.where((o) => o.status == OrderStatus.delivered).toList();

    final List<Widget> pages = [
      ActiveDeliveriesView(
        isOnline: _isOnline,
        orders: activeOrders,
        onAdvanceStatus: _advanceOrderStatus,
        onActionTrigger: _showSnackBar,
      ),
      CompletedHistoryView(completedOrders: completedOrders),
      EarningsAndWalletView(
        completedOrders: completedOrders,
        cashInHand: _walletBalance,
        onDepositCash: () {
          setState(() => _walletBalance = 0);
          _showSnackBar('Cash balance settled with hub!');
        },
      ),
    ];

    return Scaffold(
      appBar: AppBar(
        title: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              'SwiftRider',
              style: TextStyle(fontWeight: FontWeight.bold, fontSize: 20),
            ),
            Text(
              _isOnline ? 'Accepting new orders' : 'You are currently offline',
              style: TextStyle(
                fontSize: 12,
                color: _isOnline ? Colors.green.shade700 : Colors.grey.shade600,
              ),
            ),
          ],
        ),
        actions: [
          Padding(
            padding: const EdgeInsets.only(right: 12.0),
            child: FilterChip(
              selected: _isOnline,
              label: Text(
                _isOnline ? 'ONLINE' : 'OFFLINE',
                style: TextStyle(
                  fontWeight: FontWeight.bold,
                  color: _isOnline ? Colors.white : Colors.black87,
                ),
              ),
              selectedColor: Colors.green.shade600,
              checkmarkColor: Colors.white,
              onSelected: (bool value) {
                setState(() => _isOnline = value);
              },
            ),
          ),
        ],
      ),
      body: pages[_selectedIndex],
      bottomNavigationBar: NavigationBar(
        selectedIndex: _selectedIndex,
        onDestinationSelected: (int index) {
          setState(() => _selectedIndex = index);
        },
        destinations: [
          NavigationDestination(
            icon: Badge(
              label: Text('${activeOrders.length}'),
              isLabelVisible: activeOrders.isNotEmpty,
              child: const Icon(Icons.delivery_dining_outlined),
            ),
            selectedIcon: const Icon(Icons.delivery_dining),
            label: 'Active',
          ),
          const NavigationDestination(
            icon: Icon(Icons.history_outlined),
            selectedIcon: Icon(Icons.history),
            label: 'History',
          ),
          const NavigationDestination(
            icon: Icon(Icons.account_balance_wallet_outlined),
            selectedIcon: Icon(Icons.account_balance_wallet),
            label: 'Earnings',
          ),
        ],
      ),
    );
  }
}

// ============================================================================
// 4. ACTIVE DELIVERIES TAB
// ============================================================================

class ActiveDeliveriesView extends StatelessWidget {
  final bool isOnline;
  final List<DeliveryOrder> orders;
  final Function(DeliveryOrder) onAdvanceStatus;
  final Function(String) onActionTrigger;

  const ActiveDeliveriesView({
    super.key,
    required this.isOnline,
    required this.orders,
    required this.onAdvanceStatus,
