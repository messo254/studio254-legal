# Privacy Policy for Studio254

**Effective Date:** November 27, 2026

Studio254 ("we," "our," or "us") operates the **Studio254** mobile application (the "App"). This Privacy Policy explains how we collect, use, store, and protect your information when you use our App and services.

## 1. Information We Collect
When you create an account and use Studio254, we collect only the information necessary to provide our fitness, nutrition, social, and membership services:
- **Account Information:** Name, email address, phone number, profile avatar/background preferences, and encrypted login credentials (or Sign in with Apple identity tokens).
- **Fitness, Check-In & Progress Data:** Gym check-in/check-out timestamps, workout logs, training history, earned achievement badges, auto-tracked and manual fitness goals, body metrics (weight, height, age, gender), step counts, and progress photos you voluntarily upload.
- **Physical Activity, Motion Sensors, Background Sync & Android Health Connect:**
  - **Android Health Connect (`android.permission.health.READ_STEPS` & `android.permission.health.READ_HEALTH_DATA_IN_BACKGROUND`):** With your explicit permission, Studio254 requests read-only access to **Steps**—including optional background read access—through Android Health Connect to sync today's and yesterday's step counts (as well as historical step intervals) from connected fitness apps and wearables (such as Samsung Health and Google Fit) alongside your device's built-in physical activity sensor.
  - **iOS Motion & Fitness & Background App Refresh:** With your explicit permission on iOS, Studio254 reads daily and historical step counts from Apple CoreMotion / device pedometer sensors and periodically syncs today's and yesterday's step counts via Background App Refresh while you remain signed in.
  - Step count data is stored on-device and synced to your Studio254 account—both in the foreground and periodically in the background—to display your daily progress toward your 10,000-step goal, render historical step charts (Day, Week, Month, 6 Months, Year), update Home Screen widgets, update auto-tracked step goals, and power optional Friends & Groups leaderboards and 1v1 comparisons without requiring you to manually open the app each day. You can revoke foreground or background Health Connect, Background App Refresh, or Physical Activity permissions at any time through your device's system Settings.
- **Nutrition, Hydration & Dietary Data:** Meal logs, food items, serving quantities, calorie totals, macronutrient breakdowns (protein, carbohydrates, and fat), daily nutrition targets, hydration/water intake logs (volume in milliliters and drink labels), daily hydration targets, and optional meal photos you voluntarily upload.
- **Social, Group, Class & Chat Data:** Friend connections, private group memberships, group-scoped gym class enrollments and waitlists, community challenge participation, shared workouts, and messages sent in group or challenge chat rooms.
- **Camera & Photo Library Access:** Requested strictly on-demand when you choose to scan a packaged food barcode or capture/attach a profile, progress, or meal photo. Live camera frames used for barcode scanning are processed locally on your device to read the barcode number and are never recorded or uploaded.
- **Payment & Subscription Information:** Subscription tier, transaction status, and M-Pesa payment reference numbers processed via Safaricom Daraja API. We do not store your M-Pesa PIN.
- **Device & Diagnostic Data:** Basic network status, Expo push notification tokens (for workout, friend request, shared workout, class, and account recovery alerts), and server error/health logs used to maintain offline sync and app stability.

## 2. How We Use Your Information
We use the information we collect to:
- Create and manage your Studio254 member account and authenticate your sessions securely.
- Track your gym check-ins, workouts, progress photos, foreground and background daily walking and gym step activity, hydration logs, calories, macronutrients, automatic achievement badges, and auto-tracked fitness goals.
- Calculate personalized calorie, macro, and hydration targets and look up nutritional facts for scanned barcodes or user-initiated AI meal estimations.
- Power social and gym features—including accepted friend leaderboards, group rankings, group-scoped class schedules and bookings, 1v1 stat comparisons, and workout sharing—strictly within the gyms, groups, and friends you explicitly connect with.
- Process membership subscriptions and verify M-Pesa payments.
- Sync offline activity when your device reconnects to the internet.
- Deliver optional workout, class booking, friend/chat, and daily step goal notifications.

## 3. Data Storage, Security & Zero AI Training
Your data is transmitted over encrypted HTTPS connections and stored on secure cloud servers. Authentication tokens, rate-limiting safeguards, and passwords are encrypted and protected using industry-standard security controls.

Studio254 strictly prohibits using your personal, fitness, biometric, hydration, nutrition, or Health Connect data (including background or foreground step counts, meal logs, workout history, and uploaded photos) to train, fine-tune, or benchmark artificial intelligence or machine learning models—whether internally or with third parties.

## 4. Third-Party Services, Optional AI Estimator & Health Connect Limited Use
We share limited, necessary data only with trusted service providers required to operate the App:
- **Android Health Connect / Apple Motion Sensors:** Accessed strictly with your explicit permission under Google's Health Connect Permissions Policy (including Background Read Limited Use requirements) and Apple's developer guidelines. Health Connect step data is never transferred to third-party data brokers, advertising networks, or analytics resellers.
- **Safaricom (M-Pesa Daraja API):** Phone number and payment amount to process STK Push subscription payments.
- **Open Food Facts (`world.openfoodfacts.org`):** When you scan or enter a product barcode in the Nutrition Tracker, only the numeric barcode string is sent to the public Open Food Facts API to retrieve nutritional facts. No user ID, name, email, or personal health data is shared.
- **Optional User-Configured AI Nutrition Providers (BYOK / OAuth):** If you voluntarily connect your own third-party AI credential (OpenAI, Anthropic, Google Gemini API key, or ChatGPT session token) to estimate calories and macros from a food description, Studio254 acts solely as a stateless pass-through proxy—forwarding your food description and credential over HTTPS directly to your selected provider. Studio254 **never logs, saves, or stores** your AI API keys, OAuth tokens, or AI estimation prompts on our servers.
- **Expo Push Notification Service:** Delivers opt-in push alerts to your registered device token.
- **Cloud Infrastructure Providers:** Encrypted database and server hosting.

We do not sell, rent, or trade your personal information, Health Connect records, dietary or hydration logs, or fitness data to third parties.

## 5. Data Retention & Account Deletion
We retain your personal, fitness, hydration, and nutrition data for as long as your account remains active. Deleting an individual meal log, hydration log, or progress photo permanently deletes that record (and any associated image file) from our servers. Local cached step totals can be cleared at any time via **Profile → Settings → Clear Data/Delete Account → Clear All Data**, and signing out immediately stops background step syncing for your account.

You may request access to, correction of, or permanent deletion of your account and all associated records (including check-ins, workouts, meal logs, hydration logs, nutrition and water targets, goals, social connections, class enrollments, progress photos, and meal photos) at any time from the App in your **Profile** tab (**Settings → Clear Data/Delete Account → Delete Account**) or by contacting us at **studio.254@icloud.com**.

## 6. Children's Privacy
Studio254 is not intended for children under the age of 13, and we do not knowingly collect personal information from children under 13.

## 7. Changes to This Policy
We may update this Privacy Policy from time to time. Any updates will be posted at this URL with a revised effective date.

## 8. Contact Us
If you have questions about this Privacy Policy or wish to request account deletion, contact us at:
- **Email:** support@studio254.app
- **Business:** Studio254, Nairobi, Kenya
