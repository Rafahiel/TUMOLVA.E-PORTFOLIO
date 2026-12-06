<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Student E-Portfolio</title>
  <style>
    :root {
      color-scheme: light;
      font-family: system-ui, sans-serif;
      color: #172033;
      background: #f3f6fb;
    }

    * {
      box-sizing: border-box;
    }

    body {
      max-width: 1000px;
      margin: 0 auto;
      padding: 2rem 1rem;
    }

    header {
      margin-bottom: 1.5rem;
    }

    h1 {
      margin-bottom: 0.4rem;
      color: #193b70;
    }

    .card {
      margin: 1rem 0;
      padding: 1.25rem;
      background: white;
      border: 1px solid #dce3ee;
      border-radius: 12px;
      box-shadow: 0 3px 12px #1720330b;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 1rem;
    }

    label {
      display: block;
      font-weight: 650;
    }

    input {
      display: block;
      width: 100%;
      margin-top: 0.35rem;
      padding: 0.7rem;
      border: 1px solid #b8c5d8;
      border-radius: 7px;
      font: inherit;
    }

    button {
      margin-top: 1rem;
      padding: 0.7rem 1rem;
      border: 0;
      border-radius: 7px;
      background: #2459a6;
      color: white;
      font: inherit;
      font-weight: 650;
      cursor: pointer;
    }

    button:hover {
      background: #193f79;
    }

    .delete-button {
      margin: 0;
      padding: 0.4rem 0.65rem;
      background: #a52e38;
      font-size: 0.9rem;
    }

    .table-wrap {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
    }

    th, td {
      padding: 0.75rem;
      border-bottom: 1px solid #e1e7f0;
      vertical-align: top;
    }

    th {
      color: #193b70;
    }

    .privacy-note {
      color: #48566b;
      font-size: 0.95rem;
    }

    @media (max-width: 600px) {
      body {
        padding: 1rem 0.75rem;
      }

      th, td {
        padding: 0.55rem;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Student E-Portfolio</h1>
    <p>A collection of activities, achievements, and reflections.</p>
  </header>

  <main>
    <section class="card" aria-labelledby="form-title">
      <h2 id="form-title">Add an activity</h2>

      <form id="activity-form">
        <div class="form-grid">
          <label>
            Student name
            <input name="studentName" required>
          </label>

          <label>
            Section
            <input name="section" required>
          </label>

          <label>
            Grade
            <input name="grade" required>
          </label>

          <label>
            School
            <input name="school" required>
          </label>

          <label>
            Activity
            <input name="activity" required placeholder="e.g., Science project">
          </label>

          <label>
            Score received
            <input name="score" type="number" min="0" step="any" required>
          </label>

          <label>
            Score out of
            <input name="scoreOutOf" type="number" min="0.01" step="any" required>
          </label>
        </div>

        <button type="submit">Add to portfolio</button>
      </form>
    </section>

    <section class="card" aria-labelledby="entries-title">
      <h2 id="entries-title">Portfolio activities</h2>
      <p class="privacy-note">
        Entries are stored only in this browser on this device.
      </p>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Student</th>
              <th>Section</th>
              <th>Grade</th>
              <th>School</th>
              <th>Activity</th>
              <th>Score</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody id="activity-list"></tbody>
        </table>
      </div>
    </section>
  </main>

  <script>
    const STORAGE_KEY = "student-eportfolio-activities";
    const form = document.querySelector("#activity-form");
    const activityList = document.querySelector("#activity-list");

    function getActivities() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
      } catch {
        return [];
      }
    }

    function saveActivities(activities) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(activities));
    }

    function renderActivities() {
      const activities = getActivities();
      activityList.replaceChildren();

      for (const activity of activities) {
        const row = document.createElement("tr");

        const values = [
          activity.studentName,
          activity.section,
          activity.grade,
          activity.school,
          activity.activity,
          `${activity.score} / ${activity.scoreOutOf}`
        ];

        for (const value of values) {
          const cell = document.createElement("td");
          cell.textContent = value;
          row.appendChild(cell);
        }

        const actionCell = document.createElement("td");
        const deleteButton = document.createElement("button");
        deleteButton.type = "button";
        deleteButton.className = "delete-button";
        deleteButton.textContent = "Delete";
        deleteButton.setAttribute(
          "aria-label",
          `Delete activity: ${activity.activity}`
        );
        deleteButton.addEventListener("click", () => {
          saveActivities(getActivities().filter(item => item.id !== activity.id));
          renderActivities();
        });

        actionCell.appendChild(deleteButton);
        row.appendChild(actionCell);
        activityList.appendChild(row);
      }
    }

    form.addEventListener("submit", event => {
      event.preventDefault();

      const data = new FormData(form);
      const score = Number(data.get("score"));
      const scoreOutOf = Number(data.get("scoreOutOf"));

      if (scoreOutOf <= 0 || score > scoreOutOf) {
        alert("Enter a valid score that is no greater than the score out of.");
        return;
      }

      const activity = {
        id: crypto.randomUUID(),
        studentName: data.get("studentName").trim(),
        section: data.get("section").trim(),
        grade: data.get("grade").trim(),
        school: data.get("school").trim(),
        activity: data.get("activity").trim(),
        score,
        scoreOutOf
      };

      saveActivities([...getActivities(), activity]);
      form.reset();
      renderActivities();
    });

    renderActivities();
  </script>
</body>
</html>
