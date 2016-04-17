Integrating any online ordering system with a POS (point-of-sale) system requires dealing with three issues:
* Menu management and synchronization
* Order submission and handling
* Payment processing

### Menu management and synchronization
Wix Restaurants supports three use cases for menu management.

1. **POS-based**: If the POS offers a web-based API for accessing menu data, Wix Restaurants can pull the data in real-time.
2. **Wix-based**: Menu data is  managed in Wix Restaurants, and periodically exported to the POS using the Wix Restaurants API.
3. **Independent**: Menu data is managed in both systems independently, with Wix Restaurants items manually linked to the POS items by ID.

### Order submission and handling
Wix Restaurants supports two use cases for sending orders to the POS.

1. **Push**: If the POS offers a web-based API for submitting orders to the restaurant, Wix Restaurants will push incoming orders in real-time.

2. **Pull**: The POS periodically (e.g. every 1 minute) queries the Wix Restaurants API for new orders. These are imported to the POS and marked as accepted / rejected.

### Payment processing
Wix Restaurants supports two use cases for processing customer payments.

1. **By the POS**: Payment information is securely transferred to the POS for clearing. The POS must be PCI level 1 compliant.

2. **By Wix Restaurants**: Wix Restaurants clears payments using a 3rd-party payment processor.
