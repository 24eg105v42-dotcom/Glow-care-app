Single-file React mobile app (~1,600 lines), rendered inside a realistic iPhone-style frame with status bar and notch
14 mock products across 7 categories, fully in INR (₹)
Fonts: Fraunces (headings) + Inter (body); palette: warm white, beige, light pink, lavender, deep rose accent
Screens (34 components total)
| Flow | Screens |
|---|---|
| Auth | Login / Sign up with social buttons |
| Onboarding | 5-question skin quiz → result page with personalized tips |
| Shopping | Home, Shop (search + category + concern filters), Product detail, Wishlist, Cart, Checkout (UPI/Card/COD), Order success, Order tracking, Order history |
| Skincare tools | AI camera scan (animated) → score breakdown, AM/PM routine tracker with streaks, Reminders toggle list, Before/after progress gallery |
| AI & content | Chatbot with skincare Q&A, Skin School (ingredient/education articles) |
| Account | Profile with stats, skin goal, menu hub, Notifications |
Data model: Products carry brand, price, rating, reviews, skin-type fit, concern tags, ingredients, and benefits — all filterable in Shop.
Known limitations (since it's a UI prototype, not production): no real backend, no actual camera-based ML for the skin scan (currently simulated), no real payment processor.
