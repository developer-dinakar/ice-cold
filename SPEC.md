# Agro Connect

**One-line pitch:** Helps my father manage his farming equipment, labour listings, rentals, and search on his own phone.

## 1. The person and the problem

**Person:** My father, a farmer who needs agricultural tools and labour.

**Pain:** Finding tools nearby is difficult, buying them is expensive, borrowing is difficult, and availability is unclear.

## 2. When and where they use it

On his phone, at the farm or at home, when he wants to find, rent, sell, or check farming tools and labour.

## 3. Features (most important first)

1. Equipment marketplace (list tools for rent, sale, or both, with photos, quantities, location, description, and prices).
2. Smart search (find tools and labour by name, category, location, price, and availability, with filters).
3. Labour marketplace (list and find individual workers and groups with name, contact number, number of workers, work type, wages, location, and availability).
4. Rental management (record customer name, phone number, equipment rented, quantity, rental amount, booking date, start date, expected return date, and track available/rented quantities and overdue returns).
5. Home dashboard (show total equipment, available equipment, rented equipment, labour listings, and upcoming returns).
6. Reports (show rental income, sales records, currently rented equipment, and rental history).
7. Offline storage (save all information locally on the phone without internet).
8. Backup (export and restore all application data).

## 4. The story of use

1. Your father needs a farming tool.
2. He opens Agro Connect.
3. He types the tool name in the search bar.
4. He sees the matching tools and whether each tool is available or not.

## 5. What the app remembers

Equipment listings, labour listings, rental bookings, and search history.
Real tool examples: axe, power sprayer, tractor, power tiller.

## 6. Checks

**Check 1: Search for Agricultural Equipment**
- Start: Open the app with an empty database. Add three equipment listings: Power Tiller (Location: Sulur, Rent: ₹800/day, Available quantity: 2), Tractor (Location: Palladam, Rent: ₹1,500/day, Available quantity: 1), Power Sprayer (Location: Sulur, Rent: ₹300/day, Available quantity: 5).
- Do: Open the Search screen, enter "Power Tiller" in the search box, and apply the location filter "Sulur".
- See: Only the Power Tiller listing appears, showing location Sulur, rental price ₹800/day, and available quantity 2. Tractor and Power Sprayer do not appear.

**Check 2: Add New Agricultural Equipment**
- Start: Open the app with an empty database. Navigate to the Equipment section and select "Add Equipment".
- Do: Enter Equipment Name: Power Tiller, Category: Tillage Equipment, Total Quantity: 3, Available Quantity: 3, Location: Sulur, Rental Price: ₹800 per day, Selling Price: ₹75,000, Listing Type: Both Rent and Sale, Description: Power tiller suitable for preparing agricultural land, Availability: Available. Add an equipment photo and save the listing.
- See: A success message appears, Power Tiller appears in the equipment list, total quantity shows 3, available quantity shows 3, rental price shows ₹800/day, and selling price shows ₹75,000.

**Check 3: Rent Agricultural Equipment to a Customer**
- Start: Open the app with "Power Tiller" already saved (total quantity 3, available quantity 3). Navigate to Equipment and open Power Tiller details.
- Do: Select "Rent Equipment", enter Customer Name: Ramesh, Phone Number: 9876543210, Equipment: Power Tiller, Quantity Rented: 1, Rental Price: ₹800 per day, Rental Start Date: 5 December 2026, Expected Return Date: 7 December 2026, and save the rental booking.
- See: A booking confirmation appears, total quantity remains 3, available quantity decreases from 3 to 2, rented quantity increases from 0 to 1, and the booking appears in Active Bookings and Rental History with customer name, phone number, rental amount, and dates. Closing and reopening the app keeps the booking and updated quantities saved.

**Check 4: Prevent Saving Equipment Without an Equipment Name**
- Start: Open the app, navigate to Equipment, select Add Equipment, leave Equipment Name empty, and fill in all other required fields.
- Do: Tap the Save button without entering an equipment name.
- See: The app does not save the equipment, shows "Equipment name is required.", stays on the Add Equipment screen, adds no empty listing, and keeps previously entered information in the form.

**Check 5: Validate Zero Quantity and Zero Price**
- Start: Open the app, navigate to Equipment -> Add Equipment, enter Equipment Name: Power Tiller, and fill in other required fields.
- Do: Test separately: Total Quantity 0, Available Quantity 0 (with Total Quantity 3), Rental Price ₹0, Selling Price ₹0, and negative values, tapping Save each time.
- See: Total quantity 0 is rejected for a new listing; available quantity 0 is allowed and displays "Out of Stock"; ₹0 rental or selling price asks for confirmation that it is free; negative quantities and negative prices are rejected with clear validation messages.

**Check 6: Prevent Letters in Numeric Fields**
- Start: Open the app, navigate to Equipment -> Add Equipment, and enter Equipment Name: Power Tiller.
- Do: Enter `abc` in Total Quantity, `xyz` in Available Quantity, `hello` in Rental Price, `test123` in Selling Price, and `@#$` in numeric fields.
- See: Numeric fields accept only valid numbers, letters and invalid characters are rejected with a clear validation message, the app does not crash or freeze, and invalid data is not saved.

**Check 7: Add 100 Agricultural Equipment Listings**
- Start: Open the app with an empty database and navigate to Equipment.
- Do: Add and save 100 different agricultural equipment listings with unique names, categories, quantities, locations, prices, and photos, then return to the Equipment screen.
- See: All 100 listings are saved, total equipment listing count displays 100, search and category/location filters work across all 100 listings, scrolling is smooth, and all 100 listings remain after closing and reopening the app.

## 7. Edge cases

- Empty equipment name: The app does not save, shows "Equipment name is required.", and keeps the entered form data.
- Zero quantity or price: Total quantity 0 is rejected; available quantity 0 shows "Out of Stock"; ₹0 price asks for confirmation that it is free; negative numbers are rejected.
- Letters in number fields: Letters and special characters are rejected with a clear message and are not saved.
- 100 items: All 100 listings save, search, filter, and scroll smoothly without crashing or losing data.

## 8. Look and feel

Simple, Modern, Trustworthy

## 9. Not doing

- No login or multiple user accounts (only my father uses the app on his phone).
- No online sharing or multi-user marketplace (no other farmers registering, viewing listings, or booking online).
- No synchronization between devices (no server; all data stays locally on my father's phone).

## 10. Later

- User registration and login (farmers, equipment owners, labour providers).
- Online agricultural marketplace and location-based search (village, town, GPS).
- Online booking and owner/customer profiles.
- Notifications and alerts (booking confirmations, return reminders).
- Online payments, equipment delivery/transport, and ratings/reviews.
- Advanced labour marketplace, multiple languages (Tamil, English, and more), cloud backup/sync, business analytics, and AI-based recommendations.
