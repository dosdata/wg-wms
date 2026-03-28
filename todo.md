# Frozen Bakery WMS - Project TODO

## Backend
- [x] Database Schema (Items, Lots, Transactions, Locations, Temperature Logs, Shelf Life Master)
- [x] DB Helpers (CRUD for all tables)
- [x] tRPC Routers (all feature endpoints)
- [x] Auto Expiry Calculation logic
- [x] FEFO sorting logic
- [x] Owner Notification integration (low stock, near expiry)
- [x] LLM Analytics endpoint

## Frontend - Core Layout
- [x] Theme/Styling (cold-storage elegant design)
- [x] DashboardLayout with sidebar navigation
- [x] Responsive design (Mobile + Desktop)

## Frontend - Pages
- [x] Dashboard Overview (stats, charts, alerts)
- [x] Items Master (CRUD with categories RM/WIP/FG)
- [x] Inventory Lots (list, detail, FEFO ordering)
- [x] Stock Transactions (Receive IN, Issue OUT, Adjust, Move)
- [x] Storage Locations (zones, shelves, capacity)
- [x] Temperature Log (recording and history)
- [x] FEFO Alert page (near-expiry, expired items)

## Frontend - Features
- [x] QR Code/Barcode Scanner
- [x] QR Label Generation & Printing
- [x] LLM Analytics Chat/Report
- [x] Owner Notifications (auto-trigger)

## Testing
- [x] Vitest unit tests for backend procedures (11 tests passed)

## New Features - Phase 2
- [x] Role-based Access Control: Extend role enum to admin/supervisor/operator
- [x] Role-based Access Control: Backend middleware for role-gated procedures
- [x] Role-based Access Control: Frontend conditional rendering by role
- [x] Role-based Access Control: User Management page for admin
- [x] Export PDF/Excel Reports: Stock summary report
- [x] Export PDF/Excel Reports: Temperature log report
- [x] Export PDF/Excel Reports: Stock transaction report
- [x] Export PDF/Excel Reports: Reports page with download buttons
- [x] Batch QR Label Printing: Select multiple lots and generate QR labels
- [x] Batch QR Label Printing: Print-friendly batch label layout

## New Features - Phase 3
- [x] Enhanced FEFO Alert: แสดงล็อตที่ควรจ่ายออกก่อนในหน้า Transactions
- [x] FEFO Recommendation Badge: แสดง badge แนะนำล็อตที่ต้องจ่ายออกก่อนในหน้า Lots
- [x] FEFO Priority Indicator: แสดงลำดับความเร่งด่วนของการจ่ายออกสินค้า
- [x] FEFO Notification: ส่งแจ้งเตือนให้เจ้าของเมื่อมีล็อตใกล้หมดอายุ

## New Features - Phase 4
- [x] Auto-Pick Suggestion: Backend endpoint สำหรับหาล็อตที่ควรจ่ายออกก่อน
- [x] Auto-Pick Suggestion: Frontend dialog แสดงแนะนำล็อต
- [x] Auto-Pick Suggestion: ปุ่มเลือกล็อตแนะนำอย่างรวดเร็ว

## Lots Page Improvements - Phase 5
- [x] ปรับปรุง Table Header ให้มีการจัดตำแหน่งที่ชัดเจน
- [x] เพิ่ม Bulk Actions (เลือกหลายล็อตพร้อมกัน)
- [x] เพิ่ม Export Lots Data เป็น Excel
- [x] ปรับปรุง Dialog Forms ให้มี Validation ที่ชัดเจน
- [x] เพิ่ม Lot History/Audit Trail
- [x] เพิ่ม Advanced Filters (ตามวันหมดอายุ, ตำแหน่ง, ผู้จัดจำหน่าย)
- [x] ปรับปรุง Mobile Responsive Design
- [x] เพิ่ม Keyboard Shortcuts สำหรับการทำงานเร็ว

## Bug Fixes & Improvements - Phase 6
- [x] แสดงรหัสสินค้า (Item Code) ในหน้า Transactions - Receive IN เมื่อเลือกสินค้า
- [x] แสดงรหัสสินค้า (Item Code) ในรายการเลือก Dropdown ของ Receive IN Dialog
- [x] แสดงรหัสสินค้า (Item Code) ในฟอร์ม Receive IN เมื่อเลือกสินค้า
- [x] แก้ไข Select.Item error ในหน้า Reports - value prop ต้องไม่ใช่ empty string
