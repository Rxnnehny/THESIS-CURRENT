# Quick Reference: Adding New Branches

## Current Branches
| Branch   | ID         | Color   | Email                      |
|----------|------------|---------|----------------------------|
| Ubujan   | `ubujan`   | #7C3AED | ubujan@dslaundry.com       |
| Taloto   | `taloto`   | #1D4ED8 | taloto@dslaundry.com       |
| Bingag   | `bingag`   | #D97706 | bingag@dslaundry.com       |
| Catarman | `catarman` | #C0311A | catarman@dslaundry.com     |

---

## When Adding a New Branch — Follow These Steps

### Step 1: Add Branch to Configuration

**File: `firebase-config.js`**

Add the new branch to `window.DS_BRANCHES` array:

```javascript
window.DS_BRANCHES = [
  { id: 'ubujan',   name: 'Ubujan',   color: '#7C3AED', gradient: 'linear-gradient(135deg,#7C3AED,#9D6CF5)' },
  { id: 'taloto',   name: 'Taloto',   color: '#1D4ED8', gradient: 'linear-gradient(135deg,#1D4ED8,#3B82F6)' },
  { id: 'bingag',   name: 'Bingag',   color: '#D97706', gradient: 'linear-gradient(135deg,#D97706,#F59E0B)' },
  { id: 'catarman', name: 'Catarman', color: '#C0311A', gradient: 'linear-gradient(135deg,#C0311A,#E5533A)' },
  // ADD NEW BRANCH HERE (use this format):
  { id: 'newbranch', name: 'New Branch', color: '#COLOR', gradient: 'linear-gradient(135deg,#COLOR,#LIGHTER_COLOR)' },
];
```

---

### Step 2: Add Branch CSS to `admin.html`

In the `<style>` block, add the new branch color variable and all CSS rules.
Replace `newbranch` with the actual branch ID and `#COLOR` with the chosen color:

```css
/* In :root */
--newbranch: #COLOR;

/* Branch card header */
.branch-card-header.newbranch::before { background: var(--newbranch); }

/* Branch pill badge */
.branch-pill.newbranch {
  background: linear-gradient(135deg, #COLOR, #LIGHTER_COLOR);
  box-shadow: 0 3px 12px rgba(R,G,B,.4);
}

/* Revenue text */
.branch-revenue.newbranch { color: var(--newbranch); }

/* Comparison bar fill */
.comp-fill.newbranch   { background: linear-gradient(90deg, #COLOR, #LIGHTER_COLOR); }

/* Comparison amount text */
.comp-amount.newbranch { color: var(--newbranch); }
```

---

### Step 3: Create User Account for New Branch

Open `login.html` in browser, press F12 for console, then run:

```javascript
// Replace these values:
const NEW_BRANCH = {
  email:    'newbranch@dslaundry.com',  // Branch email
  password: 'SecurePassword123!',        // Branch password
  name:     'New Branch Staff',          // Display name
  branchId: 'newbranch',                 // Must match id in DS_BRANCHES
  branchName: 'New Branch'               // Display name
};

// Create the user
firebase.auth().createUserWithEmailAndPassword(NEW_BRANCH.email, NEW_BRANCH.password)
  .then((cred) => {
    return db.collection('users').doc(cred.user.uid).set({
      role: 'branch',
      name: NEW_BRANCH.name,
      branchId: NEW_BRANCH.branchId,
      branchName: NEW_BRANCH.branchName,
      createdAt: firebase.firestore.FieldValue.serverTimestamp()
    });
  })
  .then(() => {
    console.log('✅ Branch user created!');
    return seedNewBranch(NEW_BRANCH.branchId);
  })
  .then(() => {
    console.log('✅ Branch seeded with services and addons!');
    alert('New branch setup complete!');
  })
  .catch((err) => {
    console.error('Error:', err);
    alert('Error: ' + err.message);
  });
```

---

### Step 4: Seed Services and Add-ons

```javascript
async function seedNewBranch(branchId) {
  // FLAT PRICING — not per kg. One fixed price per load.
  const services = [
    { name: 'Drop-Off, Wash, Fold', price: 210, duration: '1 day',    order: 1 },
    { name: 'Drop-Off, Wash',       price: 180, duration: 'Same day', order: 2 },
  ];

  const addons = [
    { name: 'Fabcon',    price: 15, order: 1 },
    { name: 'Bleach',    price: 15, order: 2 },
    { name: 'Detergent', price: 15, order: 3 },
  ];

  const batch = db.batch();

  services.forEach(s => {
    batch.set(db.collection('branches').doc(branchId).collection('services').doc(), s);
  });

  addons.forEach(a => {
    batch.set(db.collection('branches').doc(branchId).collection('addons').doc(), a);
  });

  batch.set(db.collection('branches').doc(branchId), {
    name: branchId.charAt(0).toUpperCase() + branchId.slice(1),
    createdAt: firebase.firestore.FieldValue.serverTimestamp(),
  }, { merge: true });

  await batch.commit();
  console.log(`✅ Seeded ${branchId}`);
}
```

---

## Checklist for New Branch Setup

- [ ] Added branch to `DS_BRANCHES` array in `firebase-config.js`
- [ ] Added all 5 CSS rules to `admin.html` (`--var`, `header`, `pill`, `revenue`, `comp-fill`, `comp-amount`)
- [ ] Created user account with `createUserWithEmailAndPassword`
- [ ] Created user document in Firestore `users/{uid}` collection
- [ ] Set role to `"branch"` and `branchId` to match branch ID
- [ ] Seeded services with **flat pricing** in `branches/{branchId}/services`
- [ ] Seeded addons in `branches/{branchId}/addons`
- [ ] Tested login with new branch credentials
- [ ] Verified data isolation (branch sees only their data)

---

## Pricing Model — FLAT RATE PER LOAD

> ⚠️ Pricing is **NOT per kilogram**. Each load has a fixed price regardless of actual weight within that load size category.

**Services:**
| Service               | Price     | Duration  |
|-----------------------|-----------|-----------|
| Drop-Off, Wash, Fold  | ₱210/load | 1 day     |
| Drop-Off, Wash        | ₱180/load | Same day  |

**Load Size Categories (machine limits):**
| Load Size | Item Types                                    |
|-----------|-----------------------------------------------|
| 8 kg      | T-shirts, Shorts, Underwear & Regular Clothing |
| 6 kg      | Blankets, Towels & Beddings                   |
| 3 kg      | Heavy Comforters                              |

**Add-ons (optional, per load):**
| Add-on    | Price |
|-----------|-------|
| Fabcon    | ₱15   |
| Bleach    | ₱15   |
| Detergent | ₱15   |

**Example totals:**
- Drop-Off, Wash, Fold + Fabcon = ₱210 + ₱15 = **₱225**
- Drop-Off, Wash + Bleach + Detergent = ₱180 + ₱15 + ₱15 = **₱210**

**NOT accepted:** Garments with beads, stuffed toys, bags, shoes, pillows, carpets & floor mats.

---

## Email Format Convention

```
{branch-id}@dslaundry.com
```

Examples:
- `ubujan@dslaundry.com`
- `taloto@dslaundry.com`
- `bingag@dslaundry.com`
- `catarman@dslaundry.com`

---

## Testing After Setup

1. **Login Test**: Log in with new branch credentials
2. **Data Isolation**: Verify branch only sees their own data
3. **Create Order**: Test creating an order — confirm flat rate appears (no kg calculation)
4. **Load Size**: Confirm load size dropdown shows 8kg / 6kg / 3kg options
5. **Admin View**: Verify admin can see all branches including new one

---

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| "Permission denied" | Check Firestore security rules |
| Branch not showing in admin | Verify `branchId` matches exactly in `DS_BRANCHES` |
| No services showing | Run `seedNewBranch()` function |
| Login fails | Check email/password in Firebase Console |
| Wrong pricing shown | Confirm service has `price` field (not `pricePerKg`) |
| Missing branch color in admin | Add all 5 CSS rules for the new branch ID |

---

**Last Updated:** 2026-04-08
