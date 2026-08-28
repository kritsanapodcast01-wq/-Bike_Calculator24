<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>คำนวณค่างวดรถจักรยานยนต์</title>
    <style>
        * { box-sizing: border-box; font-family: 'Tohoma', sans-serif; }
        body { background-color: #f4f6f9; display: flex; justify-content: center; padding: 20px; }
        .calculator-card { background: #ffffff; padding: 25px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); width: 100%; max-width: 450px; }
        h2 { text-align: center; color: #333; margin-top: 0; }
        .form-group { margin-bottom: 15px; }
        label { display: block; margin-bottom: 5px; color: #555; font-weight: bold; }
        input, select { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 16px; }
        button { width: 100%; padding: 12px; background-color: #007bff; color: white; border: none; border-radius: 6px; font-size: 18px; font-weight: bold; cursor: pointer; margin-top: 10px; }
        button:hover { background-color: #0056b3; }
        .result-box { margin-top: 20px; padding: 15px; background: #e9ecef; border-radius: 8px; text-align: center; display: none; }
        .result-box h3 { margin: 0 0 10px 0; color: #6c757d; }
        .monthly-price { font-size: 32px; color: #28a745; font-weight: bold; margin: 5px 0; }
        .detail-text { font-size: 14px; color: #6c757d; }
    </style>
</head>
<body>

<div class="calculator-card">
    <h2>คำนวณค่างวดมอเตอร์ไซค์</h2>
    
    <div class="form-group">
        <label>ราคารถ (บาท)</label>
        <input type="number" id="price" placeholder="เช่น 55000">
    </div>
    
    <div class="form-group">
        <label>เงินดาวน์ (บาท)</label>
        <input type="number" id="down" placeholder="เช่น 5000 (ใส่ 0 หากดาวน์ 0 บาท)">
    </div>
    
    <div class="form-group">
        <label>อัตราดอกเบี้ยต่อเดือน (%)</label>
        <input type="number" step="0.01" id="interest" placeholder="เช่น 1.59">
    </div>
    
    <div class="form-group">
        <label>จำนวนเดือนที่ผ่อน</label>
        <select id="months">
            <option value="12">12 เดือน (1 ปี)</option>
            <option value="18">18 เดือน (1.5 ปี)</option>
            <option value="24" selected>24 เดือน (2 ปี)</option>
            <option value="30">30 เดือน (2.5 ปี)</option>
            <option value="36">36 เดือน (3 ปี)</option>
        </select>
    </div>
    
    <button onclick="calculate()">คำนวณค่างวด</button>

    <div class="result-box" id="result">
        <h3>ผ่อนประมาณเดือนละ</h3>
        <div class="monthly-price" id="monthlyPayment">0</div>
        <div class="detail-text">ยอดจัดไฟแนนซ์: <span id="loanAmount">0</span> บาท</div>
    </div>
</div>

<script>
function calculate() {
    let price = parseFloat(document.getElementById('price').value) || 0;
    let down = parseFloat(document.getElementById('down').value) || 0;
    let interestRate = parseFloat(document.getElementById('interest').value) || 0;
    let months = parseInt(document.getElementById('months').value);

    if (price <= 0 || price < down) {
        alert('กรุณากรอกราคารถและเงินดาวน์ให้ถูกต้อง');
        return;
    }

    let loan = price - down;
    // ดอกเบี้ยรถมอเตอร์ไซค์มักคิดเป็น % ต่อเดือน
    let totalInterest = loan * (interestRate / 100) * months; 
    let totalAmount = loan + totalInterest;
    let monthly = totalAmount / months;

    document.getElementById('monthlyPayment').innerText = monthly.toLocaleString('th-TH', {maximumFractionDigits: 0}) + ' บาท';
    document.getElementById('loanAmount').innerText = loan.toLocaleString('th-TH');
    document.getElementById('result').style.display = 'block';
}
</script>

</body>
</html>
