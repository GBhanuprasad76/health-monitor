<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smart Food & Fitness Tracker</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      background: #205A28;
    }

    h1, h2 {
      text-align: center;
      color: #205A28;
    }

    .container {
      max-width: 900px;
      margin: auto;
      background: #FFFFFF;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 0 15px rgba(0,0,0,0.2);
    }

    input, select, button {
      padding: 10px;
      margin: 10px 5px;
      font-size: 16px;
      border-radius: 5px;
      border: 1px solid #205A28;
    }

    button {
      background: #C72B32;
      color: #FFFFFF;
      border: none;
      cursor: pointer;
      font-weight: bold;
    }

    button:hover {
      background: #a32028;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }

    th, td {
      border: 1px solid #ccc;
      padding: 10px;
      text-align: center;
    }

    th {
      background: #205A28;
      color: #FFFFFF;
    }

    tr:nth-child(even) {
      background: #f8f8f8;
    }

    .goal-box {
      background: #f4f8f4;
      border-left: 5px solid #205A28;
      padding: 15px;
      margin-top: 20px;
      border-radius: 8px;
    }

    #bmiResult {
      color: #205A28;
      font-weight: bold;
      text-align: center;
    }

    canvas {
      margin-top: 20px;
    }

    .center-box {
      text-align: center;
      margin-top: 20px;
    }
  </style>
</head>

<body>
  <div class="container">

    <h1>Smart Food & Fitness Tracker</h1>

    <!-- 1. BMI Calculator -->
    <div class="goal-box">
      <h2>1. BMI Calculator</h2>
      <input type="number" id="weight" placeholder="Weight (kg)">
      <input type="number" id="height" placeholder="Height (cm)">
      <button onclick="calculateBMI()">Calculate BMI</button>
      <p id="bmiResult"></p>
    </div>

    <!-- 2. Add Food -->
    <h2>2. Add Food</h2>

    <div class="center-box">
      <select id="foodSelect">
        <option value="" disabled selected>Select food...</option>
      </select>

      <br>

      <button onclick="addFood()">Add Food</button>
      <button onclick="resetTables()">Reset</button>
    </div>

    <!-- 3. Nutrition Table -->
    <h2>3. Nutrition Table</h2>

    <table id="nutritionTable">
      <thead>
        <tr>
          <th>Food</th>
          <th>Protein</th>
          <th>Fat</th>
          <th>Sugar</th>
          <th>Calcium</th>
          <th>Calories</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>

    <!-- 4. Average Exercise Recommendation -->
    <h2>4. Average Exercise Recommendation</h2>

    <table id="exerciseTable">
      <thead>
        <tr>
          <th>Avg Pushups</th>
          <th>Avg Squats</th>
          <th>Avg Pullups</th>
          <th>Avg Skipping</th>
          <th>Avg Plank (min)</th>
        </tr>
      </thead>
      <tbody>
        <tr id="exerciseAvgRow">
          <td>0</td>
          <td>0</td>
          <td>0</td>
          <td>0</td>
          <td>0</td>
        </tr>
      </tbody>
    </table>

    <!-- 5. Nutrition Analysis -->
    <h2>5. Nutrition Analysis</h2>

    <canvas id="nutritionChart"></canvas>

  </div>

  <script>
    const foods = {
      "Boiled Egg": { protein: 6, fat: 5, sugar: 0.6, calcium: 25, calories: 70 },
      "Banana": { protein: 1.3, fat: 0.3, sugar: 14, calcium: 6, calories: 90 },
      "Chicken (100g)": { protein: 27, fat: 3.6, sugar: 0, calcium: 15, calories: 250 },
      "Milk (1 glass)": { protein: 8, fat: 5, sugar: 12, calcium: 300, calories: 120 },
      "Rice (1 cup)": { protein: 4, fat: 0.4, sugar: 0, calcium: 10, calories: 200 },
      "Samosa": { protein: 4.5, fat: 17, sugar: 2.5, calcium: 30, calories: 262 },
      "Sandwich (Veg)": { protein: 8, fat: 9, sugar: 28, calcium: 60, calories: 250 }
    };

    const select = document.getElementById("foodSelect");

    Object.keys(foods).forEach(food => {
      const option = document.createElement("option");
      option.value = food;
      option.textContent = food;
      select.appendChild(option);
    });

    const nutritionTbody = document.querySelector("#nutritionTable tbody");
    let chart;
    let exerciseList = [];

    function calcExercise(calories) {
      const factor = calories / 100;

      return {
        pushups: Math.round(factor * 5),
        squats: Math.round(factor * 4),
        pullups: Math.round(factor * 2),
        skipping: Math.round(factor * 10),
        plank: Math.round(factor * 1)
      };
    }

    function addFood() {
      const food = select.value;
      if (!food) return;

      const data = foods[food];
      const ex = calcExercise(data.calories);

      const nRow = document.createElement("tr");
      nRow.innerHTML = `
        <td>${food}</td>
        <td>${data.protein}</td>
        <td>${data.fat}</td>
        <td>${data.sugar}</td>
        <td>${data.calcium}</td>
        <td>${data.calories}</td>
        <td><button onclick="removeRow(this)">Remove</button></td>
      `;
      nutritionTbody.appendChild(nRow);

      exerciseList.push(ex);

      updateExerciseAverage();
      updateChart();
    }

    function updateExerciseAverage() {
      const count = exerciseList.length;

      if (count === 0) {
        document.getElementById("exerciseAvgRow").innerHTML =
          "<td>0</td><td>0</td><td>0</td><td>0</td><td>0</td>";
        return;
      }

      let total = { pushups:0, squats:0, pullups:0, skipping:0, plank:0 };

      exerciseList.forEach(ex => {
        total.pushups += ex.pushups;
        total.squats += ex.squats;
        total.pullups += ex.pullups;
        total.skipping += ex.skipping;
        total.plank += ex.plank;
      });

      const avg = {
        pushups: Math.round(total.pushups / count),
        squats: Math.round(total.squats / count),
        pullups: Math.round(total.pullups / count),
        skipping: Math.round(total.skipping / count),
        plank: Math.round(total.plank / count)
      };

      document.getElementById("exerciseAvgRow").innerHTML = `
        <td>${avg.pushups}</td>
        <td>${avg.squats}</td>
        <td>${avg.pullups}</td>
        <td>${avg.skipping}</td>
        <td>${avg.plank}</td>
      `;
    }

    function removeRow(btn) {
      const row = btn.parentElement.parentElement;
      const index = row.rowIndex - 1;

      exerciseList.splice(index, 1);
      row.remove();

      updateExerciseAverage();
      updateChart();
    }

    function updateChart() {
      const totals = { protein:0, fat:0, sugar:0, calcium:0, calories:0 };

      nutritionTbody.querySelectorAll("tr").forEach(row => {
        const cells = row.querySelectorAll("td");
        totals.protein += parseFloat(cells[1].textContent);
        totals.fat += parseFloat(cells[2].textContent);
        totals.sugar += parseFloat(cells[3].textContent);
        totals.calcium += parseFloat(cells[4].textContent);
        totals.calories += parseFloat(cells[5].textContent);
      });

      const ctx = document.getElementById("nutritionChart").getContext("2d");

      if (chart) chart.destroy();

      chart = new Chart(ctx, {
        type: "radar",
        data: {
          labels: ["Protein", "Fat", "Sugar", "Calcium", "Calories"],
          datasets: [{
            label: "Nutritional Intake",
            data: [totals.protein, totals.fat, totals.sugar, totals.calcium, totals.calories],
            backgroundColor: "rgba(32,90,40,0.2)",
            borderColor: "#205A28",
            pointBackgroundColor: "#C72B32",
            borderWidth: 2
          }]
        }
      });
    }

    function calculateBMI() {
      const w = parseFloat(document.getElementById("weight").value);
      const h = parseFloat(document.getElementById("height").value) / 100;

      if (!w || !h) return;

      const bmi = (w / (h * h)).toFixed(1);

      document.getElementById("bmiResult").innerHTML =
        `Your BMI: <b>${bmi}</b>`;
    }

    function resetTables() {
      nutritionTbody.innerHTML = "";
      exerciseList = [];

      updateExerciseAverage();

      if (chart) chart.destroy();
    }
  </script>
</body>
</html>
