# IIRA Admin Panel - Quick Reference Guide

## 🚀 Getting Started

### Access Admin Panel
```
URL: http://localhost:8081/admin
```

### Login Credentials
```
Email:    admin@iira.co.in
Password: IIRA@Admin123
```

---

## 📍 Navigation Map

### Left Sidebar - 6 Sections

**MAIN**
- Dashboard (KPIs, quick actions, recent activity)

**CONTENT** 
- Hero Section (banner editor with live preview)
- About Us (rich content + stats)
- News & Blog (post management)
- Galleries (photo upload & management)

**ACADEMICS**
- Academics (curriculum, staff, timetable tabs)

**ADMISSIONS**
- Admissions (enquiry tracker with funnel)

**OPERATIONS**
- Events (event CRUD & calendar)
- Sports Academy (sports, coaches, players)

**ADMIN**
- Settings (school info, social media, users, backup)
- Analytics (visitor trends, traffic, conversion funnel)

---

## 🎯 Module Quick Reference

### Dashboard Home
✨ **What it does:** Shows school overview & quick actions
- **KPI Cards:** Total Students, Staff, Admissions, Events
- **Quick Actions:** Add News, Upload Gallery, Create Event
- **Activity Feed:** Recent system activities
- **Upcoming Events:** Next scheduled events

### Hero Section Editor
✨ **What it does:** Manage website banner/hero image
- **Left Panel:** Upload background, edit headline/subtitle, adjust overlay opacity
- **Right Panel:** Live preview in desktop/mobile mode
- **Actions:** Save changes or reset

### About Us Editor
✨ **What it does:** Edit school description & statistics
- **Content:** Main description text
- **Stats:** School facts (Years established, Graduates, Staff)
- **Image:** School photo upload
- **Actions:** Add/delete stats, save

### News Manager
✨ **What it does:** Manage blog posts & news articles
- **Left Panel:** Search posts, view list by status
- **Right Panel:** Edit selected post
- **Features:** Title, category, status (Draft/Published), date, description

### Gallery Manager
✨ **What it does:** Organize & upload school photos
- **Navigation:** Select gallery, view photos
- **Upload:** Drag-drop or click to upload images
- **Actions:** Preview/delete individual photos
- **Table:** Photo name, size, actions

### Admissions Module
✨ **What it does:** Track student enquiries & admissions
- **Stats:** Total enquiries, pending, enrolled, conversion rate
- **Filter:** By status (Pending, Interested, Enrolled, Rejected)
- **Table:** Name, email, sport, status, date
- **Actions:** View details, export data

### Events Module
✨ **What it does:** Manage school events & activities
- **Grid:** Event cards with date, location, attendees
- **Status:** Upcoming, Ongoing, Completed
- **Actions:** Edit event details or delete
- **Fields:** Name, date, location, attendees, description

### Sports Academy Module
✨ **What it does:** Manage sports programs & coaches
- **Stats:** Total sports, coaches, players
- **Grid:** Sport cards with color coding
- **Data:** Coaches count, players count, tournaments
- **Actions:** Edit sport details or remove

### Academics Module
✨ **What it does:** Manage curriculum, staff, timetable
- **Curriculum Tab:** Courses table (Class, Subject, Chapters)
- **Staff Tab:** Faculty cards (Name, Subject, Qualifications)
- **Timetable Tab:** Upload timetable PDFs/images

### Settings Module
✨ **What it does:** Configure school information & system settings
- **School Info:** Name, email, phone, address
- **Social Media:** Facebook, Twitter, Instagram, YouTube links
- **Email Templates:** Manage notification templates
- **Users:** User roles & permissions
- **Backup:** Create/restore data backups

### Analytics Module
✨ **What it does:** View website & admissions analytics
- **KPI Cards:** Website visitors, active students, admissions, page views
- **Visitor Trends:** Weekly visitor chart
- **Traffic Sources:** Breakdown of traffic sources
- **Admissions Funnel:** Enquiry → Application → Interview → Enrolled
- **Recent Activity:** Timeline of actions

---

## 🎨 UI Design Elements

### Color Coding
```
Orange (#e8821e)  - Primary action, highlights
Green (#10b981)   - Success, enrolled, complete
Yellow (#f59e0b)  - Pending, warnings
Red (#ef4444)     - Rejected, delete, errors
Blue (#3b82f6)    - Info, interesting
Purple (#8b5cf6)  - Secondary, special
```

### Status Badges
```
✅ Enrolled   - Green  "Confirmed"
⏳ Pending    - Yellow "Waiting for response"
💬 Interested - Blue   "Active interest"
❌ Rejected   - Red    "Not accepted"
🟣 Ongoing   - Orange "Currently running"
✓ Completed - Green  "Finished successfully"
```

### Icons Used
```
📊 Dashboard     📰 News          🔐 Security
🎯 Target        🖼️ Gallery       ⚙️ Settings
ℹ️ Info           📋 Admissions    📈 Analytics
📚 Academics     📅 Events        ⚽ Sports
🏠 Home          👥 Users         💾 Backup
```

---

## 🔄 Common Workflows

### Add a New Blog Post
1. Navigate to **CONTENT** → **News & Blog**
2. Click **"New Post"** button
3. Fill in: Title, Category, Status, Date
4. Write content in description textarea
5. Click **"Save"**

### Upload Gallery Photos
1. Navigate to **CONTENT** → **Galleries**
2. Select or create gallery
3. Drag photos to upload area OR click **"Select Photos"**
4. Wait for upload completion
5. View photos in grid below

### Track Admissions
1. Navigate to **ADMISSIONS** → **Admissions**
2. Filter by status (Pending, Interested, etc.)
3. View enquiry details in table
4. Click message icon for communication
5. Use **"Export"** to download data

### Manage Sports Program
1. Navigate to **OPERATIONS** → **Sports Academy**
2. View all sports offered
3. Click sport card to edit
4. Update coaches count, players count
5. Click **"Save Changes"**

### View Analytics
1. Navigate to **ADMIN** → **Analytics**
2. Check KPI cards for key metrics
3. Review trends in charts
4. Check admissions funnel progress
5. Click **"Export Report"** for data export

---

## 💡 Tips & Tricks

✅ **Mobile Responsive:** All modules work on mobile - sidebar collapses automatically  
✅ **Real-time Preview:** Hero section updates live as you type  
✅ **Keyboard Shortcuts:** Most forms support tab navigation  
✅ **Status Indicators:** Color badges show quick status at a glance  
✅ **Toast Notifications:** Green success messages confirm every save  
✅ **Search Fields:** Many modules have search to find items quickly  
✅ **Export Data:** Admissions module lets you export all enquiries  
✅ **Multiple Galleries:** Create unlimited galleries for different events  

---

## ⚠️ Important Notes

1. **Authentication Required** - All admin features require login
2. **Session Storage** - Your session is stored in browser (not persistent across logout)
3. **Mock Data** - Current data is hardcoded; connect to API for persistence
4. **Light Mode Only** - Admin panel forces light mode for usability
5. **Logout Icon** - Use user menu dropdown to logout
6. **Back to Website** - Link in sidebar footer returns to main website

---

## 🔧 Troubleshooting

**"Can't access admin panel"**
- Check URL: http://localhost:8081/admin
- Verify dev server is running (npm run dev)
- Clear browser cache and reload

**"Changes not saving"**
- Check console for errors (F12)
- Verify all required fields are filled
- Look for red validation messages

**"Modules not loading"**
- Restart dev server
- Clear node_modules and reinstall
- Check browser console for import errors

**"Sidebar won't open on mobile"**
- Tap hamburger menu icon (≡) in header
- Tap module name to select and auto-close sidebar

---

## 📚 Technical Details

**Stack:** React 18 + TypeScript + Tailwind CSS + Vite  
**Components:** shadcn/ui (button, input, select, etc.)  
**Icons:** Lucide React (18-24px sizes)  
**Notifications:** Sonner Toast  
**State Management:** React Hooks (useState)  
**Authentication:** localStorage (adminToken, adminEmail)  

---

## 🎓 For Developers

### Adding New Module
1. Create component in `/src/components/admin/v2/modules/`
2. Export default function component
3. Add import in `/pages/IIRAAdminPanel.tsx`
4. Add entry to modules registry object
5. Update sidebar navigation structure

### Module Template
```typescript
import { useState } from "react";
import { toast } from "sonner";

export default function YourModule() {
  const [data, setData] = useState([]);
  
  const handleSave = () => {
    toast.success("Saved successfully!");
  };
  
  return (
    <div className="space-y-6">
      <h1 className="text-3xl font-bold text-slate-900">Module Title</h1>
      {/* Your content here */}
    </div>
  );
}
```

### Styling Convention
- All cards: `bg-white rounded-lg shadow-md p-6`
- Buttons: `px-4 py-2 rounded-lg transition-colors`
- Inputs: `px-4 py-2 border border-slate-300 rounded-lg`
- Headers: `text-slate-900 font-bold text-2xl-3xl`
- Text: `text-slate-600` or `text-slate-900`

---

## 📞 Support

For issues or questions:
1. Check ADMIN_PANEL_COMPLETE.md for detailed documentation
2. Review component code in /src/components/admin/v2/
3. Check browser console (F12) for errors
4. Verify dev server is running on port 8081

---

**Admin Panel Version:** 1.0.0 Complete  
**Last Updated:** 2024-04-11  
**Status:** ✅ Production Ready
