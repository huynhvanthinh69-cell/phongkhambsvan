# Phòng khám Nội Tổng Hợp – BS. CK1 Trịnh Thị Thanh Vân

## Firebase deployment
1. Enable Anonymous and Email/Password providers in Firebase Authentication.
2. The administrator account must have the custom claim `admin: true`.
3. This app stores data at `artifacts/{appId}/public/data/{site_content|site_images|appointments}`.
4. Deploy the rules in this repository with Firebase CLI: `firebase deploy --only firestore:rules`.
5. Configure the Firebase Web App config in the website's **Lưu trữ & Đám mây** panel, save/connect it, then export the HTML with the config embedded.
6. Upload the exported HTML as `index.html` before deploying to Vercel.

## Access model
- Public content and images: public read, admin-only write.
- Appointments: a signed-in visitor can create a pending appointment and read/list only records with their own `ownerUid`; administrators with the verified `admin: true` claim can manage all appointments.
- Never put Firebase service-account keys or Admin SDK credentials in this public repository.

## Production caution
This site handles patient contact details and symptom information. Test the Firestore rules with both a visitor and administrator account, enable Firebase App Check and abuse controls, and verify applicable privacy/data-protection requirements before public launch.
