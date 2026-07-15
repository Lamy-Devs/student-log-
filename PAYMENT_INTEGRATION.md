# Paystack Payment Integration for Hostel Booking

## Overview
The CUK Student Portal now includes a complete Paystack payment integration for hostel room bookings. The system supports both **production mode** (with real Paystack credentials) and **demo mode** (for testing).

## Features Implemented

### 1. Database Schema
- Added payment-related columns to the `bookings` table:
  - `payment_status`: Track payment state (unpaid, pending, completed, failed)
  - `payment_reference`: Unique reference from Paystack
  - `payment_amount`: Booking fee (12,000 KES)
  - `payment_currency`: Currency code (KES)

### 2. Booking Flow with Payment
```
User Books Room → Fill Dates → Confirm Booking → Payment Modal → 
Demo/Paystack Payment → Verification → Success Page → Confirmed Booking
```

### 3. Components Created

#### PaymentModal.tsx
- Displays booking fee (12,000 KES)
- Shows student email and booking details
- "Pay with Paystack" button triggers payment
- Shows payment status and loading states

#### BookingStatusCard.tsx (Enhanced)
- Displays both booking and payment status
- Shows payment amount and status badges
- Color-coded status indicators (pending, completed, failed)

### 4. Server Actions

#### initializePayment() - `app/actions/payment.ts`
- Initializes payment with Paystack API or demo mode
- Creates payment reference and updates booking
- Returns authorization URL for payment

#### verifyPayment() - Automatic callback
- Verifies payment with Paystack
- Updates booking status to "confirmed" on success
- Updates booking status to "pending" on failure

### 5. API Routes

#### `/api/payment/demo` - Demo Payment Page
- Beautiful demo payment interface for testing
- Shows payment details and amount
- "Complete Payment" button simulates payment flow
- No actual charges in demo mode

#### `/api/payment/verify` - Payment Verification
- Receives payment verification data
- Updates booking and payment status in database
- Returns success/failure response

#### `/api/payment/callback` - Paystack Webhook (Production)
- Receives payment callbacks from Paystack
- Verifies transaction authenticity
- Updates booking status automatically

### 6. Success Page
- Displays payment confirmation with reference number
- Shows booking confirmation details
- Auto-redirects to dashboard after 3 seconds

## How to Use

### Demo Mode (Current Setup)
1. No Paystack credentials needed
2. Click "Hostel Room Booking" from sidebar
3. Select available room and click "Book This Room"
4. Fill in check-in/check-out dates
5. Click "Confirm Booking"
6. Payment modal appears showing 12,000 KES fee
7. Click "Pay with Paystack" → Demo payment page opens
8. Click "Complete Payment" on demo page
9. Payment confirms and booking is marked as "confirmed"

### Production Mode (With Paystack Credentials)

#### Step 1: Get Paystack Credentials
1. Sign up at [Paystack Dashboard](https://dashboard.paystack.com)
2. Go to Settings → Developer
3. Copy your:
   - Public Key (pk_test_...)
   - Secret Key (sk_test_...)

#### Step 2: Set Environment Variables
Add to your project environment or `.env.local`:
```env
PAYSTACK_PUBLIC_KEY=pk_test_your_public_key
PAYSTACK_SECRET_KEY=sk_test_your_secret_key
NEXT_PUBLIC_BASE_URL=https://your-domain.com
```

#### Step 3: Configure Paystack Webhook
1. Go to Paystack Dashboard → Settings → API Keys & Webhooks
2. Add webhook URL: `https://your-domain.com/api/payment/callback`
3. Select events: `charge.success`

#### Step 4: Test the Flow
1. Use the app as normal
2. System automatically switches to real Paystack integration
3. Students complete actual payments through Paystack
4. Payment confirmations sent automatically

## Booking Fee
- **Amount**: 12,000 KES (Kenyan Shillings)
- **Purpose**: Hostel room booking security deposit
- **Refundable**: Can be configured based on your policy
- **Currency**: KES (automatically converted to kobo for Paystack API)

## Payment Status Tracking

### Booking Statuses
- `pending` - Awaiting payment
- `confirmed` - Payment completed
- `cancelled` - Booking cancelled
- `checked_in` - Student checked into room
- `checked_out` - Student checked out

### Payment Statuses
- `unpaid` - No payment attempted
- `pending` - Payment in progress
- `completed` - Payment successful
- `failed` - Payment failed

## Security Features

1. **Payment Reference Uniqueness**
   - Each booking gets a unique payment reference
   - Prevents duplicate payments

2. **User Scoping**
   - Bookings are scoped to the logged-in student
   - Only student's own bookings are visible

3. **Verification**
   - Paystack webhook validates all payments
   - Booking status only updates after verification

4. **Error Handling**
   - Failed payments don't confirm bookings
   - Clear error messages for users
   - Bookings remain in "pending" status until payment succeeds

## Troubleshooting

### Issue: Payment Modal Not Appearing
- Check if dates are properly filled in booking form
- Browser console may show validation errors
- Ensure form shows no required field warnings

### Issue: Demo Payment Not Working
- Clear browser cache and cookies
- Try in incognito/private mode
- Check browser console for JavaScript errors

### Issue: Paystack Integration Not Working
- Verify PAYSTACK_SECRET_KEY is set correctly
- Check dashboard for test vs live keys
- Ensure NEXT_PUBLIC_BASE_URL matches your domain
- Check Paystack dashboard for failed transactions

## Database Queries

### View All Bookings with Payment Status
```sql
SELECT 
  b.id,
  b.status,
  b.payment_status,
  b.payment_amount,
  b.payment_reference,
  r.room_number
FROM bookings b
JOIN rooms r ON b.room_id = r.id
ORDER BY b.created_at DESC;
```

### Find Unpaid Bookings
```sql
SELECT * FROM bookings 
WHERE payment_status = 'unpaid' 
ORDER BY created_at DESC;
```

### Calculate Total Revenue
```sql
SELECT 
  COUNT(*) as total_bookings,
  COUNT(CASE WHEN payment_status = 'completed' THEN 1 END) as paid_bookings,
  SUM(CASE WHEN payment_status = 'completed' THEN payment_amount ELSE 0 END) as total_revenue
FROM bookings;
```

## Testing Paystack Integration

### Test Cards (When Using Real Paystack Test Keys)
```
Visa: 4111 1111 1111 1111
Expiry: Any future date
CVV: Any 3 digits
PIN: 1234
OTP: 123456
```

## Files Modified/Created

### New Files
- `components/PaymentModal.tsx` - Payment UI component
- `app/actions/payment.ts` - Payment server actions
- `app/api/payment/demo/route.ts` - Demo payment page
- `app/api/payment/verify/route.ts` - Payment verification
- `app/api/payment/callback/route.ts` - Paystack webhook
- `app/payment/success/page.tsx` - Success page
- `.env.example` - Environment variables template

### Modified Files
- `lib/db/schema.ts` - Added payment fields to bookings table
- `components/BookingForm.tsx` - Integrated payment flow
- `components/HostelBookingPage.tsx` - Payment support
- `components/BookingStatusCard.tsx` - Payment status display

## Next Steps

1. **Get Paystack Credentials** (optional for demo mode)
   - Visit [Paystack Dashboard](https://dashboard.paystack.com)
   - Obtain test keys for development

2. **Set Environment Variables**
   - Add credentials to your Vercel project settings
   - Or update `.env.local` for local development

3. **Test with Real Payments**
   - Switch to production keys when ready
   - Use test cards for initial testing

4. **Monitor Payments**
   - Use Paystack dashboard to view transactions
   - Check booking status in the portal
   - Monitor webhook deliveries

## Support

For issues or questions:
- Check Paystack documentation: https://paystack.com/docs
- Review implementation in code files
- Check browser console for JavaScript errors
- Verify environment variables are set correctly
