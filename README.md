# Salary-calculator
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Salary Calculator</title>
    <link rel="stylesheet" href="style.css" />
</head>
<body>

    <div class="container">
        <h1 class="title">💼 Salary Calculator</h1>
        <p class="subtitle">Fill in the work details to compute the estimated gross pay.</p>

        <!-- Employee Info -->
        <div class="card">
            <label>Employee Name</label>
            <input type="text" id="employeeName" placeholder="Enter name" />

            <label>Daily Base Rate (Fixed)</label>
            <input type="number" id="dailyRate" value="678.20" />
        </div>

        <!-- Regular Working Days -->
        <div class="card">
            <h2>🗓 Regular Working Days</h2>

            <div class="stepper">
                <button class="step-btn" onclick="updateValue('regularDays', -1)">−</button>
                <input type="number" id="regularDays" value="23" readonly />
                <button class="step-btn" onclick="updateValue('regularDays', 1)">+</button>
            </div>
        </div>

        <!-- Special Days -->
        <div class="card">
            <h2>⭐ Special Days & Premium Pay</h2>

            <label>Rest Day OT (RDOT) — 1.30× rate</label>
            <div class="stepper">
                <button class="step-btn" onclick="updateValue('rdotDays', -1)">−</button>
                <input type="number" id="rdotDays" value="0" readonly />
                <button class="step-btn" onclick="updateValue('rdotDays', 1)">+</button>
            </div>

            <label>Regular Holiday — 0.30× premium</label>
            <div class="stepper">
                <button class="step-btn" onclick="updateValue('regHoliday', -1)">−</button>
                <input type="number" id="regHoliday" value="0" readonly />
                <button class="step-btn" onclick="updateValue('regHoliday', 1)">+</button>
            </div>

            <label>Special Holiday — 1.30× rate</label>
            <div class="stepper">
                <button class="step-btn" onclick="updateValue('specialHoliday', -1)">−</button>
                <input type="number" id="specialHoliday" value="0" readonly />
                <button class="step-btn" onclick="updateValue('specialHoliday', 1)">+</button>
            </div>
        </div>

        <!-- Output -->
        <div class="result-card">
            <h2>Total Estimated Gross Sahod</h2>
            <h1 id="totalGross" class="amount">₱0.00</h1>

            <button class="btn" onclick="calculateSalary()">Show Breakdown</button>
        </div>

    </div>

    <script src="script.js"></script>
</body>
</html>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "Poppins", sans-serif;
}

body {
    background: linear-gradient(135deg, #0d0d0d, #330045);
    color: #fff;
    display: flex;
    justify-content: center;
    padding: 30px;
}

.container {
    max-width: 450px;
    width: 100%;
}

.title {
    text-align: center;
    font-size: 32px;
    margin-bottom: 10px;
}

.subtitle {
    text-align: center;
    margin-bottom: 20px;
    color: #cccccc;
}

.card, .result-card {
    background: rgba(255, 255, 255, 0.06);
    padding: 20px;
    margin-top: 20px;
    border-radius: 15px;
    backdrop-filter: blur(10px);
    box-shadow: 0 2px 8px rgba(0,0,0,0.4);
}

h2 {
    margin-bottom: 10px;
}

label {
    display: block;
    margin: 10px 0 5px;
}

input[type="text"],
input[type="number"] {
    width: 100%;
    padding: 12px;
    border-radius: 8px;
    border: none;
    margin-bottom: 10px;
    background: rgba(255, 255, 255, 0.15);
    color: #fff;
}

.stepper {
    display: flex;
    justify-content: center;
    align-items: center;
    margin-bottom: 15px;
}

.stepper input {
    width: 90px;
    text-align: center;
    font-size: 20px;
}

.step-btn {
    width: 45px;
    height: 45px;
    border: none;
    background: #8c00ff;
    color: white;
    font-size: 22px;
    border-radius: 10px;
    margin: 0 10px;
    cursor: pointer;
    transition: 0.15s;
}

.step-btn:hover {
    background: #b84dff;
}

.amount {
    text-align: center;
    font-size: 40px;
    margin: 10px 0;
    color: #33ff66;
}

.btn {
    margin-top: 10px;
    width: 100%;
    padding: 15px;
    background: #ff00aa;
    border: none;
    border-radius: 10px;
    color: #fff;
    font-size: 18px;
    cursor: pointer;
    transition: 0.2s;
}

.btn:hover {
    background: #ff4dc4;
}

function updateValue(fieldId, change) {
    let field = document.getElementById(fieldId);
    let value = parseInt(field.value);

    value += change;
    if (value < 0) value = 0;

    field.value = value;
}

function calculateSalary() {
    let dailyRate = parseFloat(document.getElementById("dailyRate").value);
    let regularDays = parseInt(document.getElementById("regularDays").value);

    let rdot = parseInt(document.getElementById("rdotDays").value);
    let regHoliday = parseInt(document.getElementById("regHoliday").value);
    let specialHoliday = parseInt(document.getElementById("specialHoliday").value);

    // Computation logic
    let totalRegular = regularDays * dailyRate;
    let totalRDOT = rdot * dailyRate * 1.30;
    let totalRegHoliday = regHoliday * dailyRate * 0.30;
    let totalSpecialHoliday = specialHoliday * dailyRate * 1.30;

    let total = totalRegular + totalRDOT + totalRegHoliday + totalSpecialHoliday;

    document.getElementById("totalGross").innerText = "₱" + total.toFixed(2);
}
