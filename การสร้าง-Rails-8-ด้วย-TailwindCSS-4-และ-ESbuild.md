# การสร้าง Rails 8 ด้วย TailwindCSS 4 และ ESbuild

เอกสารนี้สรุปขั้นตอนการตั้งค่าแอปพลิเคชัน Rails 8 ด้วย TailwindCSS 4 และ Esbuild สำหรับการรวม JavaScript

## 0. การสร้างโปรเจกต์

แอปพลิเคชัน Rails 8 ถูกสร้างขึ้นด้วย TailwindCSS โดยใช้คำสั่งต่อไปนี้:

```bash
rails new tailrails --css tailwind
```

คำสั่งนี้จะสร้างแอปพลิเคชัน Rails ใหม่พร้อมกับ:
- Rails 8.0.2
- TailwindCSS 4 ที่กำหนดค่าไว้ล่วงหน้า
- ฐานข้อมูล SQLite
- Gem ที่จำเป็นทั้งหมดสำหรับแอปพลิเคชัน Rails สมัยใหม่

### 0.1. ติดตั้ง TailwindCSS Dependencies

หลังจากสร้างโปรเจกต์แล้ว ให้ติดตั้ง TailwindCSS CLI และ dependencies:

```bash
npm install tailwindcss @tailwindcss/cli
```

## 1. การตั้งค่าเบื้องต้น

หลังจากสร้างโปรเจกต์ ขั้นตอนแรกคือการเริ่มเซิร์ฟเวอร์ Rails เพื่อให้แน่ใจว่าทุกอย่างทำงานได้อย่างถูกต้อง

```bash
bundle exec rails s
```

เซิร์ฟเวอร์เริ่มทำงานสำเร็จที่:
- http://127.0.0.1:3000
- http://[::1]:3000

## 2. การเพิ่มการรวม JavaScript ด้วย Esbuild

ขั้นตอนต่อไปคือการเพิ่ม `esbuild` สำหรับการรวมแอสเซท JavaScript

### 2.1. เพิ่ม `jsbundling-rails` Gem

`jsbundling-rails` gem ถูกเพิ่มเข้าไปใน `Gemfile`:

```ruby
# Gemfile
gem "tailwindcss-rails"
# Build and bundle JavaScript assets with esbuild
gem "jsbundling-rails"
```

### 2.2. ติดตั้ง Gem

Gem ใหม่ถูกติดตั้งโดยใช้ Bundler:

```bash
bundle install
```

### 2.3. เรียกใช้ Esbuild Installer

ตัวติดตั้ง `esbuild` ถูกเรียกใช้เพื่อกำหนดค่าโปรเจกต์:

```bash
bundle exec rails javascript:install:esbuild
```

คำสั่งนี้ดำเนินการดังต่อไปนี้:

*   เพิ่ม `esbuild` เป็น development dependency โดยใช้ `yarn`
*   สร้าง `app/javascript/application.js` เป็น entry point สำหรับ JavaScript
*   อัปเดต `app/views/layouts/application.html.erb` เพื่อรวม JavaScript bundle
*   สร้างสคริปต์ `bin/dev` เพื่อเริ่มทั้งเซิร์ฟเวอร์ Rails และ JavaScript bundler พร้อมกัน
*   สร้าง `Procfile.dev` สำหรับสภาพแวดล้อมการพัฒนา
*   เพิ่มสคริปต์ `build` ไปยัง `package.json` สำหรับการสร้างแอสเซท JavaScript
*   สร้าง JavaScript bundle เริ่มต้น

## 3. การเพิ่มฟีเจอร์ "Hello, World!"

เพื่อสาธิตการตั้งค่า JavaScript ได้มีการเพิ่มฟีเจอร์ "Hello, World!" แบบง่ายๆ

### 3.1. สร้างฟังก์ชัน `hello_world`

ฟังก์ชัน `hello_world` ถูกเพิ่มเข้าไปใน `app/javascript/application.js`:

```javascript
// app/javascript/application.js
// Entry point for the build script in your package.json

window.hello_world = function() {
  alert("Hello, World!");
}
```

ฟังก์ชันนี้ถูกแนบไปกับออบเจ็กต์ `window` เพื่อให้สามารถเข้าถึงได้ทั่วโลก

### 3.2. เรียกใช้ฟังก์ชันจาก HTML

มีการเพิ่ม `onclick` event ไปยังแท็ก `<h1>` ใน `app/views/home/index.html.erb` เพื่อเรียกใช้ฟังก์ชัน `hello_world` เมื่อคลิก:

```erb
<%# app/views/home/index.html.erb %>
<div class="bg-gray-700 text-rose-500 p-6">
  <h1 class="font-bold text-red-500 text-4xl" onclick="hello_world()">Home#index</h1>
  <p>Find me in app/views/home/index.html.erb</p>
</div>
```

### 3.3. สร้างแอสเซท JavaScript ใหม่

สุดท้าย แอสเซท JavaScript ถูกสร้างขึ้นใหม่เพื่อรวมฟังก์ชันใหม่:

```bash
yarn build
```

## โครงสร้างโปรเจกต์สุดท้าย

โปรเจกต์ที่เสร็จสมบูรณ์ประกอบด้วย:

- **Rails 8.0.2** พร้อม asset pipeline ที่ทันสมัย
- **TailwindCSS 4** สำหรับการจัดสไตล์
- **Esbuild** สำหรับการรวม JavaScript
- **ฟังก์ชันการทำงาน JavaScript แบบโต้ตอบ** ที่สาธิตการตั้งค่าที่สมบูรณ์

## การรันแอปพลิเคชัน

### ตัวเลือกที่ 1: การใช้ bin/dev (แนะนำ)

เพื่อเริ่มสภาพแวดล้อมการพัฒนาด้วยทั้งเซิร์ฟเวอร์ Rails และการรวม JavaScript:

```bash
bin/dev
```

### ตัวเลือกที่ 2: การรันโปรเซสในเทอร์มินัลแยกกัน

เพื่อการควบคุมและการดีบักที่ดีขึ้น คุณสามารถรันแต่ละโปรเซสในเทอร์มินัลแยกกัน:

**เทอร์มินัลที่ 1 - Rails Server:**
```bash
rails server
```

**เทอร์มินัลที่ 2 - TailwindCSS Watcher:**
```bash
npm run watch:css
```

**เทอร์มินัลที่ 3 - JavaScript Build (เมื่อจำเป็น):**
```bash
yarn build
```

หมายเหตุ: โดยทั่วไปแล้ว JavaScript build จะต้องรันเมื่อคุณทำการเปลี่ยนแปลงไฟล์ JavaScript เท่านั้น TailwindCSS watcher จะสร้าง CSS ใหม่โดยอัตโนมัติเมื่อคุณทำการเปลี่ยนแปลง view หรือ stylesheet ของคุณ

### การเข้าถึงแอปพลิเคชัน

แอปพลิเคชันจะพร้อมใช้งานที่ http://localhost:3000 และการคลิกที่หัวเรื่อง "Home#index" จะแสดงการแจ้งเตือน "Hello, World!"
