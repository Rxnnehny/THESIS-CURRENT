# DS Laundry Firebase Setup Guide

## Table of Contents
1. [Creating a New Firebase Project](#1-creating-a-new-firebase-project)
2. [Enabling Authentication](#2-enabling-authentication)
3. [Setting Up Firestore Database](#3-setting-up-firestore-database)
4. [Creating the Super Admin Account](#4-creating-the-super-admin-account)
5. [Adding Branch User Accounts](#5-adding-branch-user-accounts)
6. [Setting Up Security Rules](#6-setting-up-security-rules)
7. [Pricing Configuration](#7-pricing-configuration)
8. [Adding New Branches Later](#8-adding-new-branches-later)

---

## 1. Creating a New Firebase Project

### Step-by-Step:

1. **Go to Firebase Console**
   - Visit: https://console.firebase.google.com/
   - Sign in with your Google account

2. **Create New Project**
   - Click "Add project" or "Create a project"
   - Enter project name: `ds-laundry`
   - Click "Continue"
   - (Optional) Enable Google Analytics
   - Click "Create project"
   - Wait for project creation, then click "Continue"

3. **Get Your Firebase Config**
   - Click the gear icon ⚙️ next to "Project Overview"
   - Select "Project settings"
   - Scroll down to "Your apps"
   - Click the web icon `</>`
   - Register app name: "DS Laundry Web"
   - Copy the `firebaseConfig` object — replace it in `firebase-config.js`

---

## 2. Enabling Authentication

### Enable Email/Password Sign-In:

1. In Firebase Console, click **"Authentication"** in the left sidebar
2. Click **"Get started"**
3. Go to the **"Sign-in method"** tab
4. Click on **"Email/Password"**
5. Toggle **"Enable"**
6. Click **"Save"**

### Add Authorized Domains (if deploying):
- Go to "Settings" tab in Authentication
- Add your domain to authorized domains list

---

## 3. Setting Up Firestore Database

### Create Firestore Database:

1. In Firebase Console, click **"Firestore Database"**
2. Click **"Create database"**
3. Choose **"Start in production mode"** (you'll add rules in step 6)
4. Select a location closest to the Philippines (e.g., `asia-southeast1`)
5. Click **"Done"**

### Firestore Data Structure:

```
/users/{uid}
  role: 'admin' | 'branch'
  branchId: 'ubujan' | 'taloto' | 'bingag' | 'catarman'
  branchName: string
  name: string

/branches/{branchId}/orders/{orderId}
  orderId: string        (e.g. 'LW001')
  customerId: string
  customerName: string
  service: string        (e.g. 'Drop Off (Wash, Dry, Fold)')
  loadSize: string       (e.g. '8kg', '6kg', '3kg')  ← NOT weight in kg
  amount: number         (flat rate, e.g. 200 or 179)
  addons: string[]
  status: 'pending' | 'washing' | 'ready' | 'done'
  paymentStatus: 'pending' | 'paid'
  paymentMethod: 'cash' | 'gcash' | 'maya'
  dueDate: string
  notes: string
  createdAt: timestamp

/branches/{branchId}/services/{serviceId}
  name: string
  price: number          ← FLAT price per load (NOT pricePerKg)
  duration: string
  order: number

/branches/{branchId}/addons/{addonId}
  name: string
  price: number
  order: number

/branches/{branchId}/customers/{customerId}
  name, phone, address, photoURL
  totalOrders, totalSpent, lastVisit

/branches/{branchId}/employees/{employeeId}
  name, phone, role, active, photoURL, schedule[]
```

---

## 4. Creating the Super Admin Account

Run this in the browser console while on `login.html`:

```javascript
firebase.auth().createUserWithEmailAndPassword(
  'admin@dslaundry.com',
  'AdminPassword123!'     // CHANGE THIS to a secure password
)
.then((cred) => {
  return db.collection('users').doc(cred.user.uid).set({
    role: 'admin',
    name: 'DS Laundry Admin',
    createdAt: firebase.firestore.FieldValue.serverTimestamp()
  });
})
.then(() => {
  console.log('✅ Admin account created!');
  alert('Admin account created successfully!');
})
.catch(err => {
  console.error('❌ Error:', err.message);
  alert('Error: ' + err.message);
});
```

---

## 5. Adding Branch User Accounts

### Current Branches: Ubujan · Taloto · Bingag · Catarman

Run this in the browser console while on `login.html`:

```javascript
const branchUsers = [
  {
    email:      'ubujan@dslaundry.com',
    password:   'UbujanBranch123!',    // CHANGE THIS
    name:       'Ubujan Branch Staff',
    branchId:   'ubujan',
    branchName: 'Ubujan'
  },
  {
    email:      'taloto@dslaundry.com',
    password:   'TalotoBranch123!',    // CHANGE THIS
    name:       'Taloto Branch Staff',
    branchId:   'taloto',
    branchName: 'Taloto'
  },
  {
    email:      'bingag@dslaundry.com',
    password:   'BingagBranch123!',    // CHANGE THIS
    name:       'Bingag Branch Staff',
    branchId:   'bingag',
    branchName: 'Bingag'
  },
  {
    email:      'catarman@dslaundry.com',
    password:   'CatarmanBranch123!',  // CHANGE THIS
    name:       'Catarman Branch Staff',
    branchId:   'catarman',
    branchName: 'Catarman'
  }
];

async function createBranchUsers() {
  const results = [];
  for (const branch of branchUsers) {
    try {
      const cred = await firebase.auth()
        .createUserWithEmailAndPassword(branch.email, branch.password);
      await db.collection('users').doc(cred.user.uid).set({
        role:       'branch',
        name:       branch.name,
        branchId:   branch.branchId,
        branchName: branch.branchName,
        createdAt:  firebase.firestore.FieldValue.serverTimestamp()
      });
      results.push({ email: branch.email, status: '✅ Created' });
    } catch (err) {
      results.push({ email: branch.email, status: '❌ ' + err.message });
    }
  }
  console.table(results);
  alert('Branch users setup complete! Check console for details.');
}

createBranchUsers();
```

### Individual Branch User Creation:

```javascript
async function createBranchUser(email, password, name, branchId, branchName) {
  try {
    const cred = await firebase.auth()
      .createUserWithEmailAndPassword(email, password);
    await db.collection('users').doc(cred.user.uid).set({
      role: 'branch', name, branchId, branchName,
      createdAt: firebase.firestore.FieldValue.serverTimestamp()
    });
    console.log(`✅ Created user for ${branchName}`);
  } catch (err) {
    console.error(`❌ Error for ${branchName}:`, err.message);
  }
}

// Example:
createBranchUser('bingag@dslaundry.com', 'SecurePass123!', 'Bingag Staff', 'bingag', 'Bingag');
```

---

## 6. Setting Up Security Rules

Go to **Firestore Database → Rules** tab and replace with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null
                   && get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }

    match /branches/{branchId}/{document=**} {
      // Admin can access all branches
      allow read, write: if request.auth != null
                         && get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
      // Branch staff can only access their own branch
      allow read, write: if request.auth != null
                         && get(/databases/$(database)/documents/users/$(request.auth.uid)).data.branchId == branchId;
    }
  }
}
```

---

## 7. Pricing Configuration

### ⚠️ IMPORTANT: Flat Rate Pricing (NOT per kilogram)

DS Laundry uses a **fixed price per load**, not per kg.
Load size (8kg / 6kg / 3kg) refers to the machine capacity limit — it does NOT change the price.

### Service Pricing:

| Service               | Flat Price / Load | Duration  |
|-----------------------|-------------------|-----------|
| Drop-Off, Wash, Fold  | ₱210              | 1 day     |
| Drop-Off, Wash        | ₱180              | Same day  |

### Load Size Categories:

| Load Size | Item Types                                     |
|-----------|------------------------------------------------|
| 8 kg      | T-shirts, Shorts, Underwear & Regular Clothing |
| 6 kg      | Blankets, Towels & Beddings                    |
| 3 kg      | Heavy Comforters                               |

### Add-ons:

| Add-on    | Price |
|-----------|-------|
| Fabcon    | ₱15   |
| Bleach    | ₱15   |
| Detergent | ₱15   |

### In `firebase-config.js`, the default services are stored as:

```javascript
// CORRECT — flat price per load
const _DEFAULT_SERVICES = [
  { name: 'Drop-Off, Wash, Fold', price: 210, duration: '1 day',    order: 1 },
  { name: 'Drop-Off, Wash',       price: 180, duration: 'Same day', order: 2 },
];

// ❌ WRONG — do NOT use pricePerKg
// { name: '...', pricePerKg: 200, ... }  <-- old format, no longer used
```

### Update existing branch data (if migrating from old per-kg format):

Run this in the console for each branch that has old `pricePerKg` data:

```javascript
async function migratePricingForBranch(branchId) {
  const snap = await db.collection('branches').doc(branchId).collection('services').get();
  const batch = db.batch();
  snap.docs.forEach(doc => {
    const d = doc.data();
    if (d.pricePerKg !== undefined && d.price === undefined) {
      // Map old service names to new flat prices
      const priceMap = {
        'Drop-Off, Wash, Fold': 210,
        'Drop-Off, Wash':       180,
      };
      const newPrice = priceMap[d.name] || d.pricePerKg;
      batch.update(doc.ref, { price: newPrice, pricePerKg: firebase.firestore.FieldValue.delete() });
    }
  });
  await batch.commit();
  console.log(`✅ Migrated pricing for ${branchId}`);
}

// Run for all branches:
['ubujan','taloto','bingag','catarman'].forEach(id => migratePricingForBranch(id));
```

---

## 8. Adding New Branches Later

See `ADD_NEW_BRANCH_GUIDE.md` for the complete step-by-step guide.

### Quick checklist:
1. Add to `DS_BRANCHES` in `firebase-config.js`
2. Add 5 CSS rules (color var, header, pill, revenue, comp-fill, comp-amount) in `admin.html`
3. Create Firebase Auth user
4. Create Firestore `users/{uid}` document with `role: 'branch'`
5. Seed services with **flat pricing** (`price` field, not `pricePerKg`)
6. Test login + data isolation

---

## Opening Hours Reference

Monday – Sunday: **7AM – 8PM**

**NOT accepted items:** Garments with beads, stuffed toys, bags, shoes, pillows, carpets & floor mats.

---

**Last Updated:** 2026-04-08
