# Reyu Jewels API Documentation

This document provides incredibly detailed information about all Reyu Jewels Backend API endpoints, specifically extracted line-by-line from the application routes.

**Base URL:** `http://localhost:3000/api`

---

## Table of Contents
1. [Authentication](#authentication)
2. [Admin Module](#2-admin-module)
3. [Ads Module](#3-ads-module)
4. [Auctions Module](#4-auctions-module)
5. [Auth Module](#5-auth-module)
6. [Badges Module](#6-badges-module)
7. [Bids Module](#7-bids-module)
8. [Chats Module](#8-chats-module)
9. [Deals Module](#9-deals-module)
10. [Escrow Module](#10-escrow-module)
11. [Inventory Module](#11-inventory-module)
12. [Kyc Module](#12-kyc-module)
13. [Notifications Module](#13-notifications-module)
14. [Ratings Module](#14-ratings-module)
15. [Requirements Module](#15-requirements-module)
16. [Stripe Module](#16-stripe-module)
17. [User Module](#17-user-module)
18. [Error Responses](#error-responses)
19. [Status Codes](#status-codes)

---

## Authentication

Most endpoints require a **Bearer Token**.

- **Header:** `Authorization: Bearer <your_jwt_token>`

---

## 2. Admin Module

### Get Dashboard Stats
Executes the `AdminController.getDashboardStats` handler.
- **Method:** `GET`
- **URL:** `/admin/stats`
- **Auth:** Bearer Token (Admin required)

### Get All Users
Executes the `AdminController.getAllUsers` handler.
- **Method:** `GET`
- **URL:** `/admin/users`
- **Auth:** Bearer Token (Admin required)

### Update User Status
Executes the `AdminController.updateUserStatus` handler.
- **Method:** `PATCH`
- **URL:** `/admin/users/:id/block`
- **Auth:** Bearer Token (Admin required)
- **Body (JSON):**
```json
{
    // payload dependent on AdminController.updateUserStatus
}
```

### GET admin kyc
Executes the `permit("admin"` handler.
- **Method:** `GET`
- **URL:** `/admin/kyc`
- **Auth:** Bearer Token (Admin required)

### Verify Kyc
Executes the `KycController.verifyKyc` handler.
- **Method:** `PUT`
- **URL:** `/admin/kyc/:id/verify-kyc`
- **Auth:** Bearer Token (Admin required)
- **Body (JSON):**
```json
{
    // payload dependent on KycController.verifyKyc
}
```

### Get All Ads
Executes the `AdminController.getAllAds` handler.
- **Method:** `GET`
- **URL:** `/admin/ads`
- **Auth:** Bearer Token (Admin required)

### Update Ad Status
Executes the `AdsController.updateAdStatusController` handler.
- **Method:** `PATCH`
- **URL:** `/admin/ads/:adId/status`
- **Auth:** Bearer Token (Admin required)
- **Body (JSON):**
```json
{
    // payload dependent on AdsController.updateAdStatusController
}
```

### Get All Deals
Executes the `AdminController.getAllDeals` handler.
- **Method:** `GET`
- **URL:** `/admin/deals`
- **Auth:** Bearer Token (Admin required)

### Resolve Dispute
Executes the `DealController.resolveDispute` handler.
- **Method:** `PATCH`
- **URL:** `/admin/deals/:dealId/resolve-dispute`
- **Auth:** Bearer Token (Admin required)
- **Body (JSON):**
```json
{
    // payload dependent on DealController.resolveDispute
}
```

### Get All Auctions
Executes the `AdminController.getAllAuctions` handler.
- **Method:** `GET`
- **URL:** `/admin/auctions`
- **Auth:** Bearer Token (Admin required)

---

## 3. Ads Module

### POST ads request
Executes the `adsUpload.single("media"` handler.
- **Method:** `POST`
- **URL:** `/ads/request`
- **Auth:** Bearer Token required
- **Body (JSON):**
```json
{
    // payload dependent on adsUpload.single("media"
}
```

### Get My Ads
Executes the `AdController.getMyAdsController` handler.
- **Method:** `GET`
- **URL:** `/ads/my-ads`
- **Auth:** Bearer Token required

### Get Active Ads
Executes the `AdController.getActiveAdsController` handler.
- **Method:** `GET`
- **URL:** `/ads`
- **Auth:** Not required

### Get Ad By Id
Executes the `AdController.getAdByIdController` handler.
- **Method:** `GET`
- **URL:** `/ads/:adId`
- **Auth:** Bearer Token required

### Click Ad
Executes the `AdController.clickAdController` handler.
- **Method:** `GET`
- **URL:** `/ads/:adId/click`
- **Auth:** Not required

---

## 4. Auctions Module

### Get Auctions
Executes the `AuctionController.getAuctions` handler.
- **Method:** `GET`
- **URL:** `/auctions`
- **Auth:** Not required

### Get My Auctions
Executes the `AuctionController.getMyAuctions` handler.
- **Method:** `GET`
- **URL:** `/auctions/my-auctions`
- **Auth:** Not required

### Get Auction By Id
Executes the `AuctionController.getAuctionById` handler.
- **Method:** `GET`
- **URL:** `/auctions/:auctionId`
- **Auth:** Not required

### Create Auction
Executes the `AuctionController.createAuction` handler.
- **Method:** `POST`
- **URL:** `/auctions`
- **Auth:** Bearer Token required
- **Body (JSON):**
```json
{
    // payload dependent on AuctionController.createAuction
}
```

### "auction Id"
Executes the `"auctionId"` handler.
- **Method:** `PUT`
- **URL:** `/auctions/:auctionId`
- **Auth:** Bearer Token required
- **Body (JSON):**
```json
{
    // payload dependent on "auctionId"
}
```

### "auction Id"
Executes the `"auctionId"` handler.
- **Method:** `DELETE`
- **URL:** `/auctions/:auctionId`
- **Auth:** Bearer Token required

---

## 5. Auth Module

### POST auth register
Executes the `validate(registerSchema` handler.
- **Method:** `POST`
- **URL:** `/auth/register`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on validate(registerSchema
}
```

### POST auth verify-email
Executes the `validate(verifyEmailSchema` handler.
- **Method:** `POST`
- **URL:** `/auth/verify-email`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on validate(verifyEmailSchema
}
```

### POST auth resend-otp
Executes the `validate(resendOtpSchema` handler.
- **Method:** `POST`
- **URL:** `/auth/resend-otp`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on validate(resendOtpSchema
}
```

### POST auth login
Executes the `validate(loginSchema` handler.
- **Method:** `POST`
- **URL:** `/auth/login`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on validate(loginSchema
}
```

### POST auth forgot-password
Executes the `validate(forgotPasswordSchema` handler.
- **Method:** `POST`
- **URL:** `/auth/forgot-password`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on validate(forgotPasswordSchema
}
```

### POST auth reset-password
Executes the `validate(resetPasswordSchema` handler.
- **Method:** `POST`
- **URL:** `/auth/reset-password`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on validate(resetPasswordSchema
}
```

### Logout
Executes the `AuthController.logout` handler.
- **Method:** `POST`
- **URL:** `/auth/logout`
- **Auth:** Bearer Token required
- **Body (JSON):**
```json
{
    // payload dependent on AuthController.logout
}
```

---

## 6. Badges Module

### Get My Badges
Executes the `getMyBadgesController` handler.
- **Method:** `GET`
- **URL:** `/badges/me`
- **Auth:** Bearer Token required

### Get User Badges
Executes the `getUserBadgesController` handler.
- **Method:** `GET`
- **URL:** `/badges/:userId`
- **Auth:** Not required

---

## 7. Bids Module

### Create Bid
Executes the `BidController.createBid` handler.
- **Method:** `POST`
- **URL:** `/bids`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on BidController.createBid
}
```

### Update Bid Status
Executes the `BidController.updateBidStatus` handler.
- **Method:** `PATCH`
- **URL:** `/bids/:bidId/status`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on BidController.updateBidStatus
}
```

### "auction Id"
Executes the `"auctionId"` handler.
- **Method:** `GET`
- **URL:** `/bids/auction/:auctionId`
- **Auth:** Not required

### Get Highest Bid By Auction
Executes the `BidController.getHighestBidByAuction` handler.
- **Method:** `GET`
- **URL:** `/bids/auction/:auctionId/highest`
- **Auth:** Not required

### Get My Bid
Executes the `BidController.getMyBid` handler.
- **Method:** `GET`
- **URL:** `/bids/my/:auctionId`
- **Auth:** Not required

---

## 8. Chats Module

### Initiate Conversation
Executes the `ChatController.initiateConversationController` handler.
- **Method:** `POST`
- **URL:** `/chats/initiate`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on ChatController.initiateConversationController
}
```

### Send Message
Executes the `ChatController.sendMessageController` handler.
- **Method:** `POST`
- **URL:** `/chats/send-message`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on ChatController.sendMessageController
}
```

### Get Conversation Messages
Executes the `ChatController.getConversationMessagesController` handler.
- **Method:** `GET`
- **URL:** `/chats/:conversationId`
- **Auth:** Not required

### Get User Conversations
Executes the `ChatController.getUserConversationsController` handler.
- **Method:** `GET`
- **URL:** `/chats`
- **Auth:** Not required

### Mark Conversation As Read
Executes the `ChatController.markConversationAsReadController` handler.
- **Method:** `PATCH`
- **URL:** `/chats/:conversationId`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on ChatController.markConversationAsReadController
}
```

---

## 9. Deals Module

### List Deals
Executes the `DealController.listDeals` handler.
- **Method:** `GET`
- **URL:** `/deals`
- **Auth:** Not required

### Get Deal
Executes the `DealController.getDeal` handler.
- **Method:** `GET`
- **URL:** `/deals/:dealId`
- **Auth:** Not required

### Mark Shipped
Executes the `DealController.markShipped` handler.
- **Method:** `PATCH`
- **URL:** `/deals/:dealId/ship`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on DealController.markShipped
}
```

### Confirm Delivered
Executes the `DealController.confirmDelivered` handler.
- **Method:** `PATCH`
- **URL:** `/deals/:dealId/deliver`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on DealController.confirmDelivered
}
```

### Cancel Deal
Executes the `DealController.cancelDeal` handler.
- **Method:** `PATCH`
- **URL:** `/deals/:dealId/cancel`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on DealController.cancelDeal
}
```

### Raise Dispute
Executes the `DealController.raiseDispute` handler.
- **Method:** `PATCH`
- **URL:** `/deals/:dealId/dispute`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on DealController.raiseDispute
}
```

### Resolve Dispute
Executes the `DealController.resolveDispute` handler.
- **Method:** `PATCH`
- **URL:** `/deals/:dealId/resolve-dispute`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on DealController.resolveDispute
}
```

### Generate Deal Pdf
Executes the `DealPdfController.generateDealPdf` handler.
- **Method:** `POST`
- **URL:** `/deals/:dealId/pdf`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on DealPdfController.generateDealPdf
}
```

---

## 10. Escrow Module

### Create Payment Intent For Deal
Executes the `createPaymentIntentForDeal` handler.
- **Method:** `POST`
- **URL:** `/escrow/create-payment`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on createPaymentIntentForDeal
}
```

### Release Escrow
Executes the `releaseEscrow` handler.
- **Method:** `POST`
- **URL:** `/escrow/:dealId/release`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on releaseEscrow
}
```

---

## 11. Inventory Module

### Get Inventory
Executes the `InventoryController.getInventory` handler.
- **Method:** `GET`
- **URL:** `/inventory`
- **Auth:** Not required

### Get Inventory Item
Executes the `InventoryController.getInventoryItem` handler.
- **Method:** `GET`
- **URL:** `/inventory/:inventoryId`
- **Auth:** Not required

### Create Inventory Item
Executes the `InventoryController.createInventoryItem` handler.
- **Method:** `POST`
- **URL:** `/inventory`
- **Auth:** Bearer Token required (KYC Verified Only)
- **Body (JSON):**
```json
{
    // payload dependent on InventoryController.createInventoryItem
}
```

### "inventory Id"
Executes the `"inventoryId"` handler.
- **Method:** `PUT`
- **URL:** `/inventory/:inventoryId`
- **Auth:** Bearer Token required (KYC Verified Only)
- **Body (JSON):**
```json
{
    // payload dependent on "inventoryId"
}
```

### "inventory Id"
Executes the `"inventoryId"` handler.
- **Method:** `DELETE`
- **URL:** `/inventory/:inventoryId`
- **Auth:** Bearer Token required (KYC Verified Only)

### "inventory Id"
Executes the `"inventoryId"` handler.
- **Method:** `POST`
- **URL:** `/inventory/:inventoryId/media`
- **Auth:** Bearer Token required (KYC Verified Only)
- **Body (JSON):**
```json
{
    // payload dependent on "inventoryId"
}
```

### "inventory Id"
Executes the `"inventoryId"` handler.
- **Method:** `PUT`
- **URL:** `/inventory/:inventoryId/media`
- **Auth:** Bearer Token required (KYC Verified Only)
- **Body (JSON):**
```json
{
    // payload dependent on "inventoryId"
}
```

### "inventory Id"
Executes the `"inventoryId"` handler.
- **Method:** `DELETE`
- **URL:** `/inventory/:inventoryId/media`
- **Auth:** Bearer Token required (KYC Verified Only)

---

## 12. Kyc Module

### ]
Executes the `]` handler.
- **Method:** `POST`
- **URL:** `/kyc/submit-kyc`
- **Auth:** Not required
- **Body:** `form-data`

---

## 13. Notifications Module

### Get Notifications
Executes the `NotificationController.getNotifications` handler.
- **Method:** `GET`
- **URL:** `/notifications`
- **Auth:** Not required

### Get Unread Count
Executes the `NotificationController.getUnreadCount` handler.
- **Method:** `GET`
- **URL:** `/notifications/unread-count`
- **Auth:** Not required

### Mark As Read
Executes the `NotificationController.markAsRead` handler.
- **Method:** `PATCH`
- **URL:** `/notifications/read/:notificationId`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on NotificationController.markAsRead
}
```

### Mark All As Read
Executes the `NotificationController.markAllAsRead` handler.
- **Method:** `PATCH`
- **URL:** `/notifications/read-all`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on NotificationController.markAllAsRead
}
```

---

## 14. Ratings Module

### Get My Ratings
Executes the `getMyRatingsController` handler.
- **Method:** `GET`
- **URL:** `/ratings/me`
- **Auth:** Bearer Token required

### Create Rating
Executes the `createRatingController` handler.
- **Method:** `POST`
- **URL:** `/ratings/:userId`
- **Auth:** Bearer Token required (KYC Verified Only)
- **Body (JSON):**
```json
{
    // payload dependent on createRatingController
}
```

### Get Ratings
Executes the `getRatingsController` handler.
- **Method:** `GET`
- **URL:** `/ratings/:userId`
- **Auth:** Not required

---

## 15. Requirements Module

### Get Requirements
Executes the `RequirementController.getRequirements` handler.
- **Method:** `GET`
- **URL:** `/requirements`
- **Auth:** Not required

### GET requirements :requirementId
Executes the `validate(getRequirementByIdSchema` handler.
- **Method:** `GET`
- **URL:** `/requirements/:requirementId`
- **Auth:** Not required

### POST requirements
Executes the `validate(createRequirementSchema` handler.
- **Method:** `POST`
- **URL:** `/requirements`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on validate(createRequirementSchema
}
```

### PATCH requirements :requirementId
Executes the `validate(updateRequirementSchema` handler.
- **Method:** `PATCH`
- **URL:** `/requirements/:requirementId`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on validate(updateRequirementSchema
}
```

### DELETE requirements :requirementId
Executes the `validate(deleteRequirementSchema` handler.
- **Method:** `DELETE`
- **URL:** `/requirements/:requirementId`
- **Auth:** Not required

---

## 16. Stripe Module

### Create Connected Account
Executes the `createConnectedAccount` handler.
- **Method:** `POST`
- **URL:** `/stripe/create-connected-account`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on createConnectedAccount
}
```

### Create Onboarding Link
Executes the `createOnboardingLink` handler.
- **Method:** `POST`
- **URL:** `/stripe/create-onboarding-link`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on createOnboardingLink
}
```

### Check Stripe Account Status
Executes the `checkStripeAccountStatusController` handler.
- **Method:** `GET`
- **URL:** `/stripe/account-status`
- **Auth:** Not required

---

## 17. User Module

### Get Profile
Executes the `UserController.getProfile` handler.
- **Method:** `GET`
- **URL:** `/user/profile`
- **Auth:** Not required

### Update Profile
Executes the `UserController.updateProfile` handler.
- **Method:** `PUT`
- **URL:** `/user/profile`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on UserController.updateProfile
}
```

### Save Fcm Token
Executes the `UserController.saveFcmToken` handler.
- **Method:** `POST`
- **URL:** `/user/fcm-token`
- **Auth:** Not required
- **Body (JSON):**
```json
{
    // payload dependent on UserController.saveFcmToken
}
```

---

## Error Responses

All error responses follow a consistent format:

```json
{
    "success": false,
    "message": "Error message describing what went wrong",
    "error": "ERROR_CODE",
    "statusCode": 400
}
```

### Common Error Codes

- `400` - Bad Request (Invalid input data)
- `401` - Unauthorized (Missing or invalid token)
- `403` - Forbidden (Insufficient permissions)
- `404` - Not Found (Resource doesn't exist)
- `409` - Conflict (Duplicate resource)
- `422` - Unprocessable Entity (Validation error)
- `500` - Internal Server Error

---

## Status Codes

### HTTP Status Codes Used

- `200 OK` - Request succeeded
- `201 Created` - Resource created successfully
- `204 No Content` - Request succeeded with no response body
- `400 Bad Request` - Invalid request data
- `401 Unauthorized` - Authentication required or failed
- `403 Forbidden` - Authenticated but not authorized
- `404 Not Found` - Resource not found

### Business Types

- `RETAILER` - Retail business
- `WHOLESALER` - Wholesale business
- `MANUFACTURER` - Manufacturing business
- `BROKER` - Brokerage business
