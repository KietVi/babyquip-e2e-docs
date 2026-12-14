# Platform Flow Map (từ review source code 2026-12-12)

> Nguồn: review code Babierge Platform (CakePHP 3.8.5 + Vue 2, 4 portal). Ghi theo R3: chỉ nghiệp vụ + route + vị trí file/hàm, không trích code. Route định nghĩa trong `config/routes.php`.

## Customer-facing (portal BabyQuipModern + controllers chính)

| Flow | Route chính | Mục đích | File/hàm chính |
|---|---|---|---|
| Browse/discovery | `/`, `/h/:url_name`, `/p/:partner_id`, `/a/:code` | Trang chủ, hub, shop partner, affiliate property | PagesController, HubsController, PartnersController, ItemsController |
| Cart | `/cart/*` | Xây draft reservation theo partner: add item, ngày, địa chỉ, promo/bucks/gift code, tip, self-pickup | CartController (add, view, updateReservationInfoV2, applyPromotionCode, applyBucks, applyGiftCode, addTip, confirmProvider), CartCommonComponent, HDCartComponent |
| Checkout | `/p/:id/checkout` + `/checkout/contact`, `/checkout/create-order-ajax`, `/checkout/payment/:hash`, `/checkout/process-payment/:hash`, `/checkout/confirmation/:hash`, `/checkout/survey/:hash`, CFAR routes | Contact → tạo order → Stripe → confirmation | CheckoutController, CheckoutComponent, Stripe components |
| **Airbnb webview checkout** | `/airbnb?token=<JWE>` → `/p/:id/checkout-airbnb` → `/checkout-airbnb/confirmed/:hash` | Checkout nhúng Airbnb, **guest không cần account** (JWE token auth), guest order link về account | CheckoutController::checkoutPageAirbnb, AirbnbController, AirbnbComponent, AirbnbAccountLink (Lib) |
| Reservations | `/reservations(/view/:id, /edit/:id, /modifyOrder, /cancelOrder, /reOrder)`, CFAR increase | Xem/sửa/huỷ/đặt lại đơn đã trả tiền; guest access qua session `guest_view_orders` | ReservationsController, EditReservationComponent, DashboardController |
| Sign-in email/password | `/customers/sign-in` (AJAX `Customers::login`) | Đăng nhập Customer (session `Auth.Customer`) | CustomersController::login/signIn, AuthCustomComponent, FormCustomAuthenticate, LegacyPasswordHasher |
| OTP login/signup | POST `/customers/send-sign-in-otp`, `/customers/sign-in-with-otp`, `/customers/clear-sign-in-otp-state` | Luồng "Log in or Sign up" một-mã: email lạ → tự tạo account | CustomersController::sendSignInOtp/signInWithOtp/clearSignInOtpState, sign_in.ctp (plugin BabyQuipModern) |
| Signup email+password | `/customers/create-account`, `/customers/verify/:hash`, `/customers/resend-verification-link/:hash` | Signup reCAPTCHA + verify link | CustomersController::signUp/verify, UserValidator::validatorCustomerUser, CustomerComponent::createNewCustomer |
| Password reset/change | `/customers/resetPassword`, `/customers/change-password/:hash` | Reset reCAPTCHA → link 1h → form password mới | CustomersController::resetPassword/changePassword, UsersTable::generateHash |
| Google login | `/customer/g/login(/confirm)` | OAuth2 code flow, email mới tự tạo account | CustomersController::googleLogin, Google/LoginComponent |
| Facebook login | AJAX POST `/customers/facebook-auth` | FB JS SDK token → verify Graph /me + appsecret_proof; match facebook_id → email → tạo mới | CustomersController::facebookAuth, Lib/Meta/FacebookGraphUser, facebook-login.js |
| Logout | `/customers/logout` | SSO broker logout + xoá session + redirect `?logout=1` | CustomersController::logout, Broker::logoutBabyquip, CommonComponent::customerLogout |
| Guest order lookup | `/customers/guest-view-order` | Xem 1 đơn không account: order ID + email khớp `customer_email`, đơn chưa transfer | CustomersController::guestViewOrder, ReservationsController (guest allow-list) |
| Gift cards | `/gift-cards(/payment)`, `/api/customer/gift-card/*` | Mua/đổi gift card (Lightrail) | GiftCardController, GiftCardValidator |
| Referral | `/r/:code`, `/referral`, `Referral::inviteByEmail` | Signup qua link giới thiệu + credit $20 | ReferralController, ReferralComponent |
| Party | `/party/*` | Party-hub booking | PartyController |
| Appointments | `/appointments/*` | Đặt lịch dịch vụ (consultation) có payment | AppointmentsController, AppointmentComponent |
| Saved cards/account | `/cards/*`, `/dashboard/account`, `/api/customer/sessions/*` | Quản lý thẻ Stripe, account, **session revoke (có OTP riêng)** | CardsController, Api/Customer/SessionsController |
| VRBO webview | `/vrbo/:hash` | Funnel booking cho guest VRBO | VrboController, VRBOComponent |
| Reviews | `/p/:id/review/:hash` | Review + tip sau đơn | TestimonialsController |

## Portal khác (chi tiết xem báo cáo review 2026-12-12)

- **Partner** (`/partner/*`): gear/packages CRUD, calendar + Google sync, availability, reservations (đặt hộ khách), orders (transfer, damage claim), payouts, messages, account/bank, vacations, multi-account switch, storefront preview
- **Affiliate** (`/affiliate-dashboard/*`): booking flow có tracking, marketing assets, Guesty properties, financials, **Airbnb affiliate reporting** (New/Returning, GMV), admin/support
- **Superadmin** (`/superadmin` + `/babadmin`): identify-items/catalog lớn nhất (Vue), promotions/gift-cards/holidays/events, partners (login-as, change-status, **MVR exemption bắt buộc reason**), customers/orders/charges, affiliates report/heatmap, hubs/content, Lightrail billing
- **Sessions**: quản lý device session + revoke (OTP), broker cookie persistent khi login OTP

## e2e-testing trong repo

- Thư mục `e2e-testing/` **gần rỗng**: chỉ có lockfile (Playwright + mysql2 fixtures), không có config/spec → chưa bao giờ setup hoàn chỉnh. Repo chỉ có vài smoke test node:test chạy JS template trong VM — không phải browser test
