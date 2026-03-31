<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Expense Tracker | Complete Integrated Edition</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Chart.js (to replace Recharts in a standalone file) -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        /* --- INTEGRATED CSS (FROM index.css) --- */
        :root {
            --primary: #2563eb;
            --primary-hover: #1d4ed8;
            --bg-dark: #0f172a;
            --bg-card: #1e293b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #38bdf8;
            --danger: #ef4444;
            --success: #22c55e;
            --border: #334155;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-main);
            line-height: 1.6;
            -webkit-font-smoothing: antialiased;
        }

        .container { max-width: 1200px; margin: 0 auto; padding: 2rem; }

        .card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 1rem;
            padding: 1.5rem;
            box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
            transition: var(--transition);
        }
        .card:hover { transform: translateY(-4px); border-color: var(--primary); }

        .btn {
            display: inline-flex; align-items: center; justify-content: center;
            padding: 0.75rem 1.5rem; border-radius: 0.5rem; font-weight: 600;
            cursor: pointer; border: none; transition: var(--transition); gap: 0.5rem;
        }
        .btn-primary { background-color: var(--primary); color: white; }
        .btn-primary:hover { background-color: var(--primary-hover); transform: scale(1.02); }
        .btn-danger { background-color: rgba(239, 68, 68, 0.1); color: var(--danger); border: 1px solid rgba(239, 68, 68, 0.2); }
        .btn-danger:hover { background-color: var(--danger); color: white; }

        .input-group { margin-bottom: 1.5rem; }
        .input-label { display: block; font-size: 0.875rem; font-weight: 500; color: var(--text-muted); margin-bottom: 0.5rem; }
        input, select {
            width: 100%; padding: 0.75rem; border-radius: 0.5rem; font-family: inherit;
            background-color: var(--bg-dark); border: 1px solid var(--border);
            color: var(--text-main); outline: none; transition: var(--transition);
        }
        input:focus, select:focus { border-color: var(--accent); box-shadow: 0 0 0 2px rgba(56, 189, 248, 0.2); }

        .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 3rem; }
        .logo { font-size: 1.5rem; font-weight: 800; background: linear-gradient(to right, #38bdf8, #2563eb); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.5rem; margin-bottom: 2rem; }
        .stat-card { display: flex; align-items: center; gap: 1.25rem; }
        .icon-wrapper { width: 48px; height: 48px; border-radius: 0.75rem; display: flex; align-items: center; justify-content: center; }

        .dashboard-grid { display: grid; grid-template-columns: 2fr 1fr; gap: 2rem; margin-top: 2rem; }
        @media (max-width: 968px) { .dashboard-grid { grid-template-columns: 1fr; } }

        .expense-item { display: flex; justify-content: space-between; align-items: center; padding: 1rem; border-bottom: 1px solid var(--border); transition: var(--transition); }
        .expense-item:last-child { border-bottom: none; }
        .expense-item:hover { background-color: rgba(255, 255, 255, 0.02); }

        .category-tag { font-size: 0.75rem; padding: 0.25rem 0.6rem; border-radius: 2rem; font-weight: 600; background-color: rgba(56, 189, 248, 0.1); color: var(--accent); }

        .budget-alert { background: rgba(239, 68, 68, 0.1); border: 1px solid var(--danger); color: var(--danger); padding: 1rem; border-radius: 0.5rem; margin-bottom: 2rem; display: flex; align-items: center; gap: 0.75rem; }
        
        .search-filter { display: flex; gap: 1rem; margin-bottom: 1.5rem; }
        @media (max-width: 640px) { .search-filter { flex-direction: column; } }
    </style>
</head>
<body>
    <div class="container">
        <!-- HEADER (Matches App.jsx) -->
        <header class="header">
            <div>
                <h1 class="logo">STUDENT EXPENSE TRACKER</h1>
                <p style="color: var(--text-muted)">Simple, smart, and efficient tracking.</p>
            </div>
            <div class="card" style="padding: 0.75rem 1.25rem; display: flex; align-items: center; gap: 1rem;">
                <span style="font-size: 0.8rem; color: var(--text-muted)">Monthly Budget</span>
                <input type="number" id="budget-input" value="20000" style="width: 80px; padding: 0.25rem; border: none; border-bottom: 2px solid var(--primary); background: transparent;">
            </div>
        </header>

        <!-- BUDGET ALERT (Dynamic) -->
        <div id="alert-box" style="display: none;"></div>

        <!-- STATS GRID (Matches App.jsx) -->
        <div class="stats-grid">
            <div class="card stat-card">
                <div class="icon-wrapper" style="background: rgba(37, 99, 235, 0.1); color: var(--primary);">
                    <i data-lucide="dollar-sign"></i>
                </div>
                <div>
                    <span style="font-size: 0.875rem; color: var(--text-muted)">Total Expenses</span>
                    <h2 id="total-spent" style="font-weight: 800;">₹0.00</h2>
                </div>
            </div>
            <div class="card stat-card">
                <div class="icon-wrapper" id="rem-icon-wrap" style="background: rgba(34, 197, 94, 0.1); color: #22c55e;">
                    <i data-lucide="wallet"></i>
                </div>
                <div>
                    <span style="font-size: 0.875rem; color: var(--text-muted)">Remaining Budget</span>
                    <h2 id="rem-budget" style="font-weight: 800; color: #22c55e;">₹0.00</h2>
                </div>
            </div>
            <div class="card stat-card">
                <div class="icon-wrapper" style="background: rgba(139, 92, 246, 0.1); color: #8b5cf6;">
                    <i data-lucide="trending-down"></i>
                </div>
                <div>
                    <span style="font-size: 0.875rem; color: var(--text-muted)">Expense Categories</span>
                    <h2 id="cat-count" style="font-weight: 800;">0</h2>
                </div>
            </div>
        </div>

        <!-- DASHBOARD GRID -->
        <div class="dashboard-grid">
            <main>
                <!-- ADD FORM (Matches ExpenseForm.jsx) -->
                <div class="card" style="margin-bottom: 2rem;">
                    <h3 style="margin-bottom: 1.5rem; fontWeight: 700;">Add New Expense</h3>
                    <form id="expense-form">
                        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;">
                            <div class="input-group">
                                <label class="input-label">Description</label>
                                <input type="text" id="desc" placeholder="E.g., Groceries, Uber..." required>
                            </div>
                            <div class="input-group">
                                <label class="input-label">Amount (₹)</label>
                                <input type="number" id="amt" placeholder="0.00" required>
                            </div>
                        </div>
                        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;">
                            <div class="input-group">
                                <label class="input-label">Category</label>
                                <select id="category">
                                    <option value="Food">Food</option>
                                    <option value="Transportation">Transportation</option>
                                    <option value="Entertainment">Entertainment</option>
                                    <option value="Study Materials">Study Materials</option>
                                    <option value="Rent">Rent</option>
                                    <option value="Other">Other</option>
                                </select>
                            </div>
                            <div class="input-group">
                                <label class="input-label">Date</label>
                                <input type="date" id="date">
                            </div>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">
                            <i data-lucide="plus-circle"></i> Add Expense
                        </button>
                    </form>
                </div>

                <!-- LIST (Matches ExpenseList.jsx) -->
                <div class="card">
                    <div class="search-filter">
                        <div style="flex: 1; position: relative;">
                            <i data-lucide="search" style="position: absolute; left: 12px; top: 50%; transform: translateY(-50%); color: #94a3b8; width: 18px;"></i>
                            <input type="text" id="search" placeholder="Search expenses..." style="padding-left: 2.5rem;">
                        </div>
                        <div style="minWidth: 150px;">
                            <select id="filter-cat">
                                <option value="All">All Categories</option>
                                <option value="Food">Food</option>
                                <option value="Transportation">Transportation</option>
                                <option value="Entertainment">Entertainment</option>
                                <option value="Study Materials">Study Materials</option>
                                <option value="Rent">Rent</option>
                                <option value="Other">Other</option>
                            </select>
                        </div>
                    </div>
                    <div id="list-container" style="margin-top: 1rem;"></div>
                </div>
            </main>

            <!-- ASIDE (Matches ExpenseChart.jsx) -->
            <aside>
                <div class="card" style="height: 400px; display: flex; flexDirection: column;">
                    <h3 style="margin-bottom: 1.5rem; fontWeight: 700;">Categorized Spending</h3>
                    <div style="flex: 1; position: relative;">
                        <canvas id="expenseChart"></canvas>
                    </div>
                </div>
            </aside>
        </div>
    </div>

    <script>
        // --- DATA STATE ---
        let expenses = JSON.parse(localStorage.getItem('expenses_all_in_one')) || [];
        let budget = Number(localStorage.getItem('budget_all_in_one')) || 20000;
        let chart = null;

        // Constants
        const COLORS = ['#2563eb', '#38bdf8', '#818cf8', '#6366f1', '#6d28d9', '#4f46e5'];

        // --- CORE FUNCTIONS ---
        function init() {
            lucide.createIcons();
            document.getElementById('date').value = new Date().toISOString().split('T')[0];
            document.getElementById('budget-input').value = budget;
            renderAll();
        }

        function renderAll() {
            const query = document.getElementById('search').value.toLowerCase();
            const filter = document.getElementById('filter-cat').value;
            
            const filtered = expenses.filter(exp => {
                const matchesSearch = exp.description.toLowerCase().includes(query);
                const matchesCat = filter === 'All' || exp.category === filter;
                return matchesSearch && matchesCat;
            });

            updateMetrics();
            renderList(filtered);
            updateChart();
            localStorage.setItem('expenses_all_in_one', JSON.stringify(expenses));
            localStorage.setItem('budget_all_in_one', budget);
        }

        function updateMetrics() {
            const total = expenses.reduce((s, x) => s + x.amount, 0);
            const remaining = budget - total;
            const uniqueCats = new Set(expenses.map(x => x.category)).size;

            document.getElementById('total-spent').innerText = `₹${total.toFixed(2)}`;
            const remEl = document.getElementById('rem-budget');
            remEl.innerText = `₹${remaining.toFixed(2)}`;
            document.getElementById('cat-count').innerText = uniqueCats;

            const alertBox = document.getElementById('alert-box');
            const remIconWrap = document.getElementById('rem-icon-wrap');

            if (total > budget) {
                remEl.style.color = '#ef4444';
                remIconWrap.style.color = '#ef4444';
                remIconWrap.style.background = 'rgba(239, 68, 68, 0.1)';
                alertBox.style.display = 'flex';
                alertBox.className = 'budget-alert';
                alertBox.innerHTML = `<i data-lucide="alert-triangle"></i><strong>Budget Alert:</strong> You have exceeded your monthly budget of ₹${budget}. Total spent: ₹${total.toFixed(2)}.`;
                lucide.createIcons();
            } else {
                remEl.style.color = '#22c55e';
                remIconWrap.style.color = '#22c55e';
                remIconWrap.style.background = 'rgba(34, 197, 94, 0.1)';
                alertBox.style.display = 'none';
            }
        }

        function renderList(list) {
            const container = document.getElementById('list-container');
            if (list.length === 0) {
                container.innerHTML = `<div style="padding: 2rem; text-align: center; color: #94a3b8;">No expenses found matching your criteria.</div>`;
                return;
            }

            container.innerHTML = list.map(exp => `
                <div class="expense-item">
                    <div>
                        <h4 style="font-weight: 600; font-size: 1rem;">${exp.description}</h4>
                        <div style="display: flex; gap: 1rem; margin-top: 0.25rem; font-size: 0.8rem; color: #94a3b8;">
                            <span style="display: flex; align-items: center; gap: 4px;"><i data-lucide="calendar" style="width: 12px; height: 12px;"></i> ${new Date(exp.date).toLocaleDateString()}</span>
                            <span class="category-tag" style="display: flex; align-items: center; gap: 4px;"><i data-lucide="tag" style="width: 10px; height: 10px;"></i> ${exp.category}</span>
                        </div>
                    </div>
                    <div style="display: flex; align-items: center; gap: 1.5rem;">
                        <span style="font-weight: 700; font-size: 1.1rem; color: #f8fafc;">₹${exp.amount.toFixed(2)}</span>
                        <button class="btn btn-danger" style="padding: 0.5rem;" onclick="removeEntry('${exp.id}')">
                            <i data-lucide="trash-2" style="width: 16px; height: 16px;"></i>
                        </button>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function updateChart() {
            const ctx = document.getElementById('expenseChart').getContext('2d');
            const dataMap = {};
            expenses.forEach(x => { dataMap[x.category] = (dataMap[x.category] || 0) + x.amount; });

            const labels = Object.keys(dataMap);
            const vals = Object.values(dataMap);

            if (chart) chart.destroy();
            if (labels.length === 0) return;

            chart = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: labels,
                    datasets: [{
                        data: vals,
                        backgroundColor: COLORS,
                        borderWidth: 0,
                        hoverOffset: 15
                    }]
                },
                options: {
                    maintainAspectRatio: false,
                    responsive: true,
                    plugins: {
                        legend: { position: 'bottom', labels: { color: '#94a3b8', font: { family: 'Inter', size: 10 } } }
                    },
                    cutout: '70%',
                }
            });
        }

        // --- EVENT LISTENERS ---
        document.getElementById('expense-form').onsubmit = (e) => {
            e.preventDefault();
            const entry = {
                id: Date.now().toString(),
                description: document.getElementById('desc').value,
                amount: parseFloat(document.getElementById('amt').value),
                category: document.getElementById('category').value,
                date: document.getElementById('date').value
            };
            expenses.unshift(entry);
            renderAll();
            e.target.reset();
            document.getElementById('date').value = new Date().toISOString().split('T')[0];
        };

        function removeEntry(id) {
            expenses = expenses.filter(x => x.id !== id);
            renderAll();
        }

        document.getElementById('search').oninput = renderAll;
        document.getElementById('filter-cat').onchange = renderAll;
        document.getElementById('budget-input').onchange = (e) => {
            budget = Number(e.target.value);
            renderAll();
        };

        init();
    </script>
</body>
</html>
