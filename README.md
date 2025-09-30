<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>โปรแกรมสร้างรายการข้อความตัวเลข PEGASUSS SHOP</title>
    <!-- โหลด Tailwind CSS สำหรับการจัดสไตล์ -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* กำหนดฟอนต์ Inter และการจัดกึ่งกลางพื้นฐาน */
        body {
            font-family: 'Inter', sans-serif;
            /* สีพื้นหลังหลักเป็นสีน้ำเงินเข้มเที่ยงคืนสำหรับธีมแฟนตาซี */
            background-color: #0d0c1d;
            display: flex;
            flex-direction: column; /* เปลี่ยนเป็น column เพื่อจัดเรียงการ์ดและเครดิต */
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 1rem;
            position: relative; /* สำคัญสำหรับการวางตำแหน่งพื้นหลังอนิเมชัน */
            overflow: hidden; 
        }

        /* Fantasy Animation Layer - สร้างเลเยอร์พื้นหลังเคลื่อนไหวในโทนสีม่วงสด */
        body::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            /* Gradient โทนสีม่วงสดและชมพูอมม่วง */
            background: linear-gradient(135deg, 
                #7c3aed 0%,    /* Vibrant Violet */
                #a855f7 33%,   /* Bright Purple */
                #ec4899 66%,   /* Fuchsia */
                #701a75 100%   /* Deep Magenta */
            );
            background-size: 400% 400%; /* ทำให้ Gradient ใหญ่พอที่จะเคลื่อนไหวได้ */
            opacity: 0.8; /* ความโปร่งแสงเล็กน้อย */
            animation: magicFlow 20s ease infinite; /* แอนิเมชันการไหลช้าๆ แบบต่อเนื่อง */
            z-index: -1; /* วางไว้ด้านหลังเนื้อหาหลัก */
        }

        @keyframes magicFlow {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        
        /* ปรับสไตล์สำหรับปุ่มให้สวยงาม */
        .btn-primary {
            transition: all 0.2s ease-in-out;
        }
        /* เปลี่ยนสี Shadow เป็นสีม่วงสดใส */
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(139, 92, 246, 0.6); /* Violet Shadow */
        }

        /* ตรวจสอบให้แน่ใจว่าการ์ดเนื้อหาอยู่ด้านหน้า */
        .w-full, .creator-credit {
            z-index: 10; 
        }

        /* สไตล์สำหรับโลโก้ */
        .logo-container {
            margin-bottom: 1.5rem;
            display: flex;
            justify-content: center;
        }
    </style>
</head>
<body>

    <!-- คอนเทนเนอร์หลักสำหรับแอปฯ -->
    <!-- ปรับขอบเป็นสีม่วงอ่อน -->
    <div class="w-full max-w-lg bg-white p-6 md:p-8 rounded-xl shadow-2xl border border-purple-200">
        
        <!-- โลโก้ PEGASUSS SHOP -->
        <div class="logo-container">
            <!-- 
                *** สำคัญสำหรับการโฮสต์ภายนอก: 
                คุณต้องแทนที่โค้ดใน attribute 'src' ด้านล่างนี้
                ด้วย URL สาธารณะของรูปภาพของคุณ 
                หรือหากคุณอัปโหลดไฟล์ 1000177659.png ไปยังโฮสติ้งเดียวกัน 
                ให้เปลี่ยน src เป็น: src="./1000177659.png"
            -->
            <img 
                src="uploaded:1000177659.png-1a984014-7276-4972-9666-e07171ceb54a" 
                alt="PEGASUSS SHOP Logo" 
                class="w-3/4 max-w-[200px] h-auto rounded-xl drop-shadow-md"
            >
        </div>

        <!-- เปลี่ยนสีหัวข้อเป็น Violet สดใส -->
        <h1 class="text-3xl font-extrabold text-center text-violet-600 mb-6">
            โปรแกรมสร้างรายการข้อความเรียง
        </h1>

        <!-- ส่วนของอินพุต -->
        <div class="space-y-4">
            <label for="prefixText" class="block text-sm font-medium text-gray-700">
                1. ข้อความนำหน้า (Prefix Text):
            </label>
            <input 
                type="text" 
                id="prefixText" 
                placeholder="เช่น รายการที่ " 
                class="w-full p-3 border border-gray-300 rounded-lg focus:ring-violet-500 focus:border-violet-500 shadow-sm transition duration-150 ease-in-out"
                value="รายการที่ "
            >
        </div>

        <!-- ปุ่มสร้างรายการ - เปลี่ยนเป็นสี Violet -->
        <button 
            onclick="generateList()"
            class="mt-6 w-full py-3 bg-violet-600 text-white font-semibold rounded-lg btn-primary shadow-md hover:bg-violet-700 focus:outline-none focus:ring-4 focus:ring-violet-300"
        >
            2. สร้างรายการตัวเลข 1-100
        </button>

        <!-- ส่วนของผลลัพธ์ - เปลี่ยนเป็นโทนสี Purple อ่อน -->
        <div class="mt-8 p-4 bg-purple-50 border-l-4 border-purple-500 rounded-lg">
            <h2 class="text-lg font-bold text-purple-800 mb-2">
                ผลลัพธ์ (ข้อความรันตัวเลข):
            </h2>
            <textarea 
                id="outputResult" 
                rows="10"
                readonly
                class="w-full p-3 border border-gray-300 rounded-lg text-sm font-mono text-gray-900 bg-white resize-none"
                placeholder="ผลลัพธ์จะปรากฏที่นี่... (1-100 แถวต่อกัน)"
            ></textarea>

            <!-- ปุ่มคัดลอก - เปลี่ยนเป็นสี Purple เข้ม -->
            <button 
                onclick="copyToClipboard()"
                id="copyButton"
                class="mt-3 w-full py-2 bg-purple-700 text-white text-sm font-semibold rounded-lg hover:bg-purple-800 transition duration-150"
            >
                คัดลอกข้อความ
            </button>
            <p id="copyMessage" class="text-xs text-green-600 mt-2 text-center hidden">
                คัดลอกเรียบร้อยแล้ว!
            </p>
        </div>
    </div>

    <!-- Creator Credit Section - เปลี่ยนเป็นสีม่วงอ่อน -->
    <p class="creator-credit text-sm text-center text-purple-300 opacity-75 mt-4 relative drop-shadow-lg">
        ✨ Created by PEGASUSS SHOP ✨
    </p>

    <script>
        /**
         * ฟังก์ชันหลักสำหรับสร้างรายการข้อความ
         */
        function generateList() {
            const prefixText = document.getElementById('prefixText').value;
            const outputElement = document.getElementById('outputResult');
            const copyMessageElement = document.getElementById('copyMessage');
            
            let resultText = '';
            
            // ลูปตั้งแต่ 1 ถึง 100
            for (let i = 1; i <= 100; i++) {
                // สร้างรายการโดยใช้ \n เพื่อให้แต่ละรายการเรียงลงมาโดยไม่เว้นบรรทัดว่าง
                resultText += prefixText + i + '\n';
            }
            
            // ลบ \n สุดท้ายออก เพื่อไม่ให้มีบรรทัดว่างปิดท้าย
            outputElement.value = resultText.trim();
            
            // ซ่อนข้อความคัดลอก
            copyMessageElement.classList.add('hidden');
        }

        /**
         * ฟังก์ชันคัดลอกข้อความไปยังคลิปบอร์ด
         */
        function copyToClipboard() {
            const outputElement = document.getElementById('outputResult');
            const copyMessageElement = document.getElementById('copyMessage');
            
            outputElement.select();
            outputElement.setSelectionRange(0, 99999); // สำหรับมือถือ
            
            try {
                const successful = document.execCommand('copy');
                if (successful) {
                    copyMessageElement.textContent = 'คัดลอกเรียบร้อยแล้ว!';
                    copyMessageElement.classList.remove('hidden');
                    setTimeout(() => copyMessageElement.classList.add('hidden'), 2000);
                } else {
                    console.error('ไม่สามารถคัดลอกได้');
                }
            } catch (err) {
                console.error('เกิดข้อผิดพลาดในการคัดลอก:', err);
            }
        }
        
        // รันฟังก์ชันทันทีเมื่อโหลดหน้าเว็บ เพื่อให้มีตัวอย่างปรากฏ
        window.onload = generateList;

    </script>

</body>
</html>

