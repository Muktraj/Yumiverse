# Yumiverse Food Truck Ordering Website

## Run
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge or Firefox.
3. Internet is required for Bootstrap, Google Fonts and jsPDF CDN resources.

## Included
- Customer/order desk with menu categories, search, cart and totals.
- Admin menu editor (add, edit, hide/show items).
- Order history and today's sales summary.
- Daily PDF report download.
- Admin manually pastes the feedback form URL after confirming an order; the same URL is added to a WhatsApp message for the customer.

## Important notes
- This is a front-end prototype. Data is stored in the browser's `localStorage` on the device/browser where it is used.
- It is not yet a multi-device/live hosted system. Orders entered on one device will not automatically appear on another device.
- WhatsApp is opened with a pre-filled message; staff must press Send. The site cannot silently send SMS/WhatsApp messages without an approved messaging service/API.
- The feedback form itself is managed externally (for example, your Google Form). The admin pastes that form's public URL for each order.
- There is no admin login in this prototype. Add authentication and server-side permissions before using it for real business operations.

- Each confirmed order receives a continuous token number (1, 2, 3, ...). Admin can reset the next token to 1; previously saved orders keep their original token numbers.
- Use the Print Bill button after order confirmation for a 58mm thermal-printer receipt. Select the connected mini/thermal printer in the browser print dialog. Printer driver/paper settings may need adjustment for your device.

## Online payment QR code
- Put your UPI/payment QR image in the `assets` folder and name it exactly `payment-qr.png`.
- If you want to change the QR later, replace that same image file with your new QR image (keep the filename the same).
- When payment method is `Online`, the QR appears on the order confirmation screen and on the thermal bill printout. For `Cash`, the QR is not shown.
- Use your own verified merchant UPI QR image. This website only displays the QR; it does not verify payment automatically.

- Manage Menu includes a Delete action with confirmation. Deleting a menu item does not change previously saved order history.
