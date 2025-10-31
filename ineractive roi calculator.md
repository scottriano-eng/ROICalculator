

# 📊 Interactive Learning Team AI ROI Calculator

You're absolutely right - let me create the full interactive HTML version with real-time calculations, visual charts, and a much more robust experience!







*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',system-ui,sans-serif;background:linear-gradient(135deg,#667eea 0%,#764ba2 100%);min-height:100vh;padding:20px}
.app-container{max-width:1400px;margin:0 auto;background:white;border-radius:20px;box-shadow:0 20px 60px rgba(0,0,0,0.3);overflow:hidden}
.header{background:linear-gradient(135deg,#4A90E2,#5C7A99);color:white;padding:40px;text-align:center}
.header h1{font-size:36px;margin-bottom:10px;font-weight:700}
.header p{font-size:16px;background:#2C3744;border-bottom:3px solid #4A90E2}
.nav-tab{flex:1;padding:18px;text-align:center;color:white;cursor:pointer;font-weight:600;font-size:15px;transition:all 0.3s;border:none;background:transparent}
.nav-tab:hover{background:rgba(74,144,226,0.2)}
.nav-tab.active{background:#4A90E2;border-bottom:3px solid #2ECC71}
.content{padding:40px}
.section{display:none}
.section.active{display:block}
.form-group{margin-bottom:25px}
.form-group label{display:block;font-weight:600;color:#2C3744;margin-bottom:8px;font-size:14px}
.form-group input,.form-group select{width:100%;padding:12px 16px;border:2px solid #E1E6ED;border-radius:8px;font-size:15px;transition:border 0.3s}
.form-group input:focus,.form-group select:focus{outline:none;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px;margin-top:20px}
.metric-card{background:linear-gradient(135deg,#F5F7FA,#E8F4F8);padding:25px;border-radius:12px;border-left:5px solid #4A90E2}
.metric-card .label{font-size:13px;color:#5C7A99;text-letter-spacing:1px;margin-bottom:8px}
.metric-card .value{font-size:32px;font-weight:700;color:#2C3744}
.metric-card .subtext{font-size:12px;color:#5C7A99;margin-top:5px}
.task-table{width:100%;border-collapse:collapse;margin-top:20px;font-size:14px}
.task-table th{background:#2C3744;color:white;padding:14px 10px;text-align:left;font-weight:600;font-size:13px}
.task-table td{padding:12px 10px;border-bottom:1px solid #E1E6ED}
.task-table tr:hover{background:#F5F7FA}
.task-table input,.task-table select{padding:8px;border:1px solid #E1E6ED;border-radius:6px;width:100%;font-size:13px}
.task-table input:focus,.task-table select:focus{outline:none;border:none;border-radius:8px;font-weight:600;cursor:pointer;font-size:14px;transition:all 0.3s}
.btn-primary{background:#4A90E2;color:white}
.btn-primary:hover{background:#3A7BC8;box-shadow:0 4px 12px rgba(74,144,226,0.4)}
.btn-success{background:#2ECC71;color:white}
.btn-success:hover{background:#27AE60;box-shadow:0 4px 12px rgba(46,204,113,0.4)}
.btn-danger{background:#E74C3C;color:white;padding:8px 12px;font-size:12px}
.btn-danger:hover{background:#C0392B}
.btn-group{display:flex;gap:10px;margin:20px 0}
.priority-high{background:#2ECC71;color:white;padding:4px 10px;border-radius:6px;font-size:11px;font-weight:600}
.priority-medium{background:#F39C12;color:white;padding:4px 10px;border-radius:6px;font-size:11px;font-weight:600}
.priority-low{background:#E74C3C;color:white;padding:4px 10px;border-radius:6px;font-size:11px;font-weight:600}
.dashboard-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:20px;margin-bottom:30px}
.dashboard-card{background:white;border-radius:12px;padding:25px;box-shadow:0 2px 12px rgba(0,0,0,0.08);border-top:4px solid}
.dashboard-card.blue{color:#5C7A99;text-letter-spacing:1px;margin-bottom:12px}
.dashboard-card .card-value{font-size:42px;font-weight:700;color:#2C3744;margin-bottom:8px}
.dashboard-card .card-subtitle{font-size:13px;color:#5C7A99}
.chart-container{background:white;padding:25px;border-radius:12px;box-shadow:0 2px 12px rgba(0,0,0,0.08);margin:20px 0}
.tool-comparison{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:20px;margin:30px 0}
.tool-card{background:linear-gradient(135deg,#F5F7FA,#FFFFFF);padding:25px;border-radius:12px;border-left:5px solid;box-shadow:0 2px 8px rgba(0,0,0,0.06)}
.tool-card h3{margin-bottom:15px;color:#2C3744;font-size:18px}
.tool-metric{display:flex;justify-content:space-between;margin:10px 0;padding:10px 0;border-bottom:1px solid #E1E6ED}
.tool-metric:last-child{border-bottom:none}
.tool-metric .label{color:#5C7A99;font-size:13px}
.tool-metric .value{font-weight:700;color:#2C3744;font-size:15px}
.recommendation-box{background:linear-gradient(135deg,#E8F8F5,#D5F4E6);border-left:5px solid #2ECC71;padding:25px;border-radius:12px;margin:20px 0}
.recommendation-box h3{color:#27AE60;margin-bottom:15px;font-size:20px}
.recommendation-box ul{list-style:none;padding:0}
.recommendation-box li{padding:12px 0;border-bottom:1px solid rgba(46,204,113,0.2);font-size:14px;line-height:1.6}
.recommendation-box li:last-child{border-bottom:none}
.recommendation-box strong{color:#27AE60}
.export-section{background:#F5F7FA;padding:30px;border-radius:12px;margin-top:30px;text-align:center}
.export-section h3{margin-bottom:20px;color:#2C3744}

  .baseline-grid,.dashboard-grid,.tool-comparison{grid-template-columns:1fr}
  .task-table{font-size:12px}
  .task-table th,.task-table td{padding:8px 5px}
}





  
    📊 Learning Team AI ROI Calculator
    Interactive tool to calculate and visualize the return on investment for AI tools in your learning team
  

  
    1️⃣ Team Baseline
    2️⃣ Task Inventory
    3️⃣ ROI Dashboard
  

  
    
    
      Team Baseline Configuration
      Set your team's capacity and cost parameters. These values will be used to calculate ROI across all tasks.
      
      
        Team Size (Full-Time Equivalents)
        
      
      
      
        Average Loaded Cost per Hour (Include salary + benefits)
        
      
      
      
        Annual Working Hours per Person
        
      

      
        
      

      
        Next: Task Inventory →
      
    

    
    
      Task Inventory
      List all tasks where AI tools can provide efficiency gains. The calculator will automatically compute hours saved and annual value.
      
      
        ➕ Add New Task
        📋 Load Example Data
      

      
        
          
            
              Task Name
              Owner
              Hrs/Week
              AI Tool
              Efficiency Gain %
              Hours Saved/Year
              Annual Value
              Priority
              Action
            
          
          
            
          
        
      

      
        ← Back
        Next: View Dashboard →
      
    

    
    
      ROI Dashboard - Executive Summary
      
      
        
      

      
        📈 Hours Saved by AI Tool
        
      

      
        💰 Annual Value by Tool
        
      

      
        
      

      
        🎯 Top 10 Highest-Value Tasks
        
      

      
        
      

      
        📥 Export Your Analysis
        Download your complete ROI analysis as an Excel file to share with leadership
        ⬇️ Download Excel Report
      

      
        ← Back to Tasks
      
    
  



// Global state
let tasks = [];
let baseline = {
  teamSize: 8,
  hourlyCost: 65,
  annualHours: 2000
};

// Initialize
document.addEventListener('DOMContentLoaded', function(){
  calculateBaseline();
  loadExampleData();
});

// Navigation
function showSection(index){
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
  document.getElementById('section-'+index).classList.add('active');
  document.querySelectorAll('.nav-tab')[index].classList.add('active');
  
  if(index === 2){
    updateDashboard();
  }
}

// Baseline calculations
function calculateBaseline(){
  baseline.teamSize = parseInt(document.getElementById('teamSize').value) || 8;
  baseline.hourlyCost = parseInt(document.getElementById('hourlyCost').value) || 65;
  baseline.annualHours = parseInt(document.getElementById('annualHours').value) || 2000;
  
  const totalCapacity = baseline.teamSize * baseline.annualHours;
  const totalCost = totalCapacity * baseline.hourlyCost;
  
  document.getElementById('baselineMetrics').innerHTML = `
    
      Total Annual Capacity
      ${totalCapacity.toLocaleString()}
      hours per year
    
    
      Total Annual Cost
      $${totalCost.toLocaleString()}
      loaded cost
    
    
      Cost Per Hour
      $${baseline.hourlyCost}
      average loaded rate
    
  `;
  
  updateTaskTable();
}

// Task management
function addTask(){
  tasks.push({
    name: '',
    owner: '',
    hoursPerWeek: 0,
    tool: 'PartyRock',
    efficiencyGain: 0
  });
  updateTaskTable();
}

function removeTask(index){
  tasks.splice(index, 1);
  updateTaskTable();
}

function updateTask(index, field, value){
  tasks[index][field] = value;
  updateTaskTable();
}

function loadExampleData(){
  tasks = [
    {name: 'Data analysis for PV Review', owner: 'Maria', hoursPerWeek: 8, tool: 'PartyRock', efficiencyGain: 15},
    {name: 'Curriculum mapping', owner: 'Ben', hoursPerWeek: 5, tool: 'AgentZ', efficiencyGain: 20},
    {name: 'Assessment question design', owner: 'Ben', hoursPerWeek: 3, tool: 'ChatGPT', efficiencyGain: 10},
    {name: 'Publish to learning portal', owner: 'Ben', hoursPerWeek: 2, tool: 'AgentZ', efficiencyGain: 60},
    {name: 'Training launch emails', owner: 'Team', hoursPerWeek: 4, tool: 'AgentZ', efficiencyGain: 25},
    {name: 'Learner evaluation synthesis', owner: 'Ben', hoursPerWeek: 6, tool: 'ChatGPT', efficiencyGain: 20},
    {name: 'Report generation (Tableau/QS)', owner: 'Maria', hoursPerWeek: 10, tool: 'PartyRock', efficiencyGain: 12},
    {name: 'Internal auditing', owner: 'Team', hoursPerWeek: 3, tool: 'AgentZ', efficiencyGain: 30}
  ];
  updateTaskTable();
}

function updateTaskTable(){
  const tbody = document.getElementById('taskTableBody');
  tbody.innerHTML = '';
  
  tasks.forEach((task, index) => {
    const annualHours = task.hoursPerWeek * 50;
    const hoursSaved = annualHours * (task.efficiencyGain / 100);
    const annualValue = hoursSaved * baseline.hourlyCost;
    
    let priority = 'LOW';
    let priorityClass = 'priority-low';
    if(annualValue > 10000){
      priority = 'HIGH';
      priorityClass = 'priority-high';
    } else if(annualValue > 5000){
      priority = 'MEDIUM';
      priorityClass = 'priority-medium';
    }
    
    const row = document.createElement('tr');
    row.innerHTML = `
      
      
      
      
        
          PartyRock
          AgentZ
          ChatGPT
          AI Studio Oracle
          Quick Suite
        
      
      
      ${hoursSaved.toFixed(1)}
      $${annualValue.toLocaleString(undefined, {maximumFractionDigits:0})}
      ${priority}
      ✕
    `;
    tbody.appendChild(row);
  });
  
  // Add totals row
  const totalHoursPerWeek = tasks.reduce((sum, t) => sum + (t.hoursPerWeek || 0), 0);
  const totalHoursSaved = tasks.reduce((sum, t) => {
    const annualHours = t.hoursPerWeek * 50;
    return sum + (annualHours * (t.efficiencyGain / 100));
  }, 0);
  const totalValue = totalHoursSaved * baseline.hourlyCost;
  
  const totalsRow = document.createElement('tr');
  totalsRow.style.background = '#F5F7FA';
  totalsRow.style.fontWeight = '700';
  totalsRow.innerHTML = `
    TOTALS
    ${totalHoursPerWeek.toFixed(1)}
    
    ${totalHoursSaved.toFixed(1)}
    $${totalValue.toLocaleString(undefined, {maximumFractionDigits:0})}
    
  `;
  tbody.appendChild(totalsRow);
}

// Dashboard calculations
function updateDashboard(){
  const totalHoursSaved = tasks.reduce((sum, t) => {
    const annualHours = t.hoursPerWeek * 50;
    return sum + (annualHours * (t.efficiencyGain / 100));
  }, 0);
  
  const totalValue = totalHoursSaved * baseline.hourlyCost;
  const totalCapacity = baseline.teamSize * baseline.annualHours;
  const percentFreed = (totalHoursSaved / totalCapacity * 100).toFixed(1);
  const ftesGained = (totalHoursSaved / 2000).toFixed(2);
  
  // Dashboard metrics
  document.getElementById('dashboardMetrics').innerHTML = `
    
      Total Tasks Analyzed
      ${tasks.length}
      AI-enhanced workflows
    
    
      Hours Saved Per Year
      ${totalHoursSaved.toFixed(0)}
      ${percentFreed}% of team capacity
    
    
      Annual Value
      $${totalValue.toLocaleString(undefined, {maximumFractionDigits:0})}
      Time savings value
    
    
      FTE Equivalent
      ${ftesGained}
      Full-time equivalents gained
    
  `;
  
  // Tool comparison
  const toolData = {};
  tasks.forEach(t => {
    if(!toolData[t.tool]){
      toolData[t.tool] = {tasks: 0, hoursSaved: 0, value: 0};
    }
    toolData[t.tool].tasks++;
    const annualHours = t.hoursPerWeek * 50;
    const saved = annualHours * (t.efficiencyGain / 100);
    toolData[t.tool].hoursSaved += saved;
    toolData[t.tool].value += saved * baseline.hourlyCost;
  });
  
  // Tool comparison cards
  const implementationCosts = {
    'PartyRock': 2000,
    'AgentZ': 6000,
    'ChatGPT': 500,
    'AI Studio Oracle': 4000,
    'Quick Suite': 5000
  };
  
  const colors = {
    'PartyRock': '#4A90E2',
    'AgentZ': '#2ECC71',
    'ChatGPT': '#F39C12',
    'AI Studio Oracle': '#9B59B6',
    'Quick Suite': '#E74C3C'
  };
  
  let toolComparisonHTML = '';
  Object.keys(toolData).forEach(tool => {
    const data = toolData[tool];
    const implCost = implementationCosts[tool] || 3000;
    const netROI = data.value - implCost;
    const payback = (implCost / data.value * 12).toFixed(1);
    
    toolComparisonHTML += `
       toolData[t].hoursSaved);
  
  const data = [{
    x: tools,
    y: hours,
    type: 'bar',
    marker: {
      color: ['#4A90E2','#2ECC71','#F39C12','#9B59B6','#E74C3C']
    }
  }];
  
  const layout = {
    margin: {l:60, r:40, t:20, b:80},
    xaxis: {title: 'AI Tool'},
    yaxis: {title: 'Hours Saved per Year'},
    plot_bgcolor: '#F5F7FA',
    paper_bgcolor: 'white'
  };
  
  Plotly.newPlot('toolChart', data, layout, {responsive: true, displaylogo: false});
}

function createValueChart(toolData){
  const tools = Object.keys(toolData);
  const values = tools.map(t => toolData[t].value);
  
  const data = [{
    labels: tools,
    values: values,
    type: 'pie',
    marker: {
      colors: ['#4A90E2','#2ECC71','#F39C12','#9B59B6','#E74C3C']
    },
    textinfo: 'label+percent',
    textposition: 'outside'
  }];
  
  const layout = {
    margin: {l:20, r:20, t:20, b:20},
    showlegend: true,
    legend: {x: 0, y: 1}
  };
  
  Plotly.newPlot('valueChart', data, layout, {responsive: true, displaylogo: false});
}

function createTopTasksChart(){
  const tasksWithValue = tasks.map(t => {
    const annualHours = t.hoursPerWeek * 50;
    const hoursSaved = annualHours * (t.efficiencyGain / 100);
    const value = hoursSaved * baseline.hourlyCost;
    return {name: t.name, value: value, tool: t.tool};
  });
  
  tasksWithValue.sort((a, b) => b.value - a.value);
  const top10 = tasksWithValue.slice(0, 10);
  
  const data = [{
    y: top10.map(t => t.name).reverse(),
    x: top10.map(t => t.value).reverse(),
    type: 'bar',
    orientation: 'h',
    marker: {
      color: top10.map(t => {
        const colors = {'PartyRock':'#4A90E2','AgentZ':'#2ECC71','ChatGPT':'#F39C12','AI Studio Oracle':'#9B59B6','Quick Suite':'#E74C3C'};
        return colors[t.tool] || '#5C7A99';
      }).reverse()
    },
    text: top10.map(t => '$'+t.value.toLocaleString(undefined, {maximumFractionDigits:0})).reverse(),
    textposition: 'outside'
  }];
  
  const layout = {
    margin: {l:200, r:80, t:20, b:60},
    xaxis: {title: 'Annual Value ($)'},
    yaxis: {title: ''},
    plot_bgcolor: '#F5F7FA',
    paper_bgcolor: 'white'
  };
  
  Plotly.newPlot('topTasksChart', data, layout, {responsive: true, displaylogo: false});
}

function createRecommendations(toolData, implementationCosts){
  const recommendations = [];
  
  Object.keys(toolData).forEach(tool => {
    const data = toolData[tool];
    const implCost = implementationCosts[tool] || 3000;
    const payback = implCost / data.value * 12;
    const netROI = data.value - implCost;
    
    recommendations.push({
      tool: tool,
      value: data.value,
      implCost: implCost,
      payback: payback,
      netROI: netROI,
      tasks: data.tasks
    });
  });
  
  recommendations.sort((a, b) => a.payback - b.payback);
  
  let html = '🎯 Investment Recommendations';
  
  recommendations.forEach((rec, i) => {
    let tier = 'Tier 3: Long-term';
    let emoji = '🔴';
    if(rec.payback 
        ${emoji} ${tier}: ${rec.tool}
        ${rec.tasks} tasks • $${rec.value.toLocaleString(undefined, {maximumFractionDigits:0})} annual value • 
        $${rec.implCost.toLocaleString()} investment • ${rec.payback.toFixed(1)} month payback • 
        $${rec.netROI.toLocaleString(undefined, {maximumFractionDigits:0})} Year 1 net ROI
      
    `;
  });
  
  html += '';
  document.getElementById('recommendations').innerHTML = html;
}

function exportToExcel(){
  try{
    if(typeof XLSX === 'undefined'){
      alert('Excel library not loaded. Please refresh and try again.');
      return;
    }
    
    const wb = XLSX.utils.book_new();
    
    // Sheet 1: Team Baseline
    const baselineData = [
      ['Learning Team AI ROI Calculator - Team Baseline'],
      [''],
      ['Field', 'Value', 'Notes'],
      ['Team Size', baseline.teamSize, 'Full-time equivalents'],
      ['Avg. Loaded Cost/Hour', '$'+baseline.hourlyCost, 'Include salary + benefits'],
      ['Annual Working Hours/Person', baseline.annualHours, 'Standard working hours'],
      ['Total Annual Capacity (hrs)', baseline.teamSize * baseline.annualHours, 'Auto-calculated'],
      ['Total Annual Cost', '$'+(baseline.teamSize * baseline.annualHours * baseline.hourlyCost).toLocaleString(), 'Auto-calculated']
    ];
    const ws1 = XLSX.utils.aoa_to_sheet(baselineData);
    ws1['!cols'] = [{wch:35},{wch:20},{wch:50}];
    XLSX.utils.book_append_sheet(wb, ws1, 'Team Baseline');
    
    // Sheet 2: Task Inventory
    const taskData = [['Task Name','Owner','Hrs/Week','Annual Hours','AI Tool','Efficiency Gain %','Hours Saved/Year','Annual Value','Priority']];
    tasks.forEach(t => {
      const annualHours = t.hoursPerWeek * 50;
      const hoursSaved = annualHours * (t.efficiencyGain / 100);
      const value = hoursSaved * baseline.hourlyCost;
      const priority = value > 10000 ? 'HIGH' : value > 5000 ? 'MEDIUM' : 'LOW';
      taskData.push([t.name, t.owner, t.hoursPerWeek, annualHours, t.tool, t.efficiencyGain, hoursSaved.toFixed(1), '$'+value.toFixed(0), priority]);
    });
    const ws2 = XLSX.utils.aoa_to_sheet(taskData);
    ws2['!cols'] = [{wch:30},{wch:12},{wch:12},{wch:14},{wch:14},{wch:20},{wch:18},{wch:18},{wch:12}];
    XLSX.utils.book_append_sheet(wb, ws2, 'Task Inventory');
    
    // Sheet 3: ROI Dashboard
    const totalHoursSaved = tasks.reduce((sum, t) => sum + (t.hoursPerWeek * 50 * t.efficiencyGain / 100), 0);
    const totalValue = totalHoursSaved * baseline.hourlyCost;
    const dashData = [
      ['Learning Team AI ROI Calculator - Executive Dashboard'],
      [''],
      ['OVERALL IMPACT SUMMARY'],
      ['Total Tasks Analyzed', tasks.length],
      ['Total Hours Saved/Year', totalHoursSaved.toFixed(0)],
      ['Total Annual Value', '$'+totalValue.toFixed(0)],
      ['% of Team Capacity Freed', (totalHoursSaved / (baseline.teamSize * baseline.annualHours) * 100).toFixed(1) + '%'],
      ['Equivalent FTEs Gained', (totalHoursSaved / 2000).toFixed(2)]
    ];
    const ws3 = XLSX.utils.aoa_to_sheet(dashData);
    ws3['!cols'] = [{wch:35},{wch:20}];
    XLSX.utils.book_append_sheet(wb, ws3, 'ROI Dashboard');
    
    // Download
    XLSX.writeFile(wb, 'Learning_Team_AI_ROI_Analysis.xlsx');
    
  }catch(err){
    console.error('Export error:', err);
    alert('Error exporting to Excel: ' + err.message);
  }
}




  
    📋
    DATA SOURCES & ASSUMPTIONS
  
  
    Source: Interactive ROI calculator based on your previous session framework
    Data Verification:
    
      ✅ All calculations use real-time formulas based on your input data
      ✅ Example data from Ben's team (8 people, $65/hr, 8 tasks) pre-loaded for reference
      ✅ Charts and metrics update automatically as you modify tasks
      ⚠️ Assumption: Implementation costs set to industry estimates ($2K-$6K per tool) - Reason: Based on typical training, SOP development, and setup costs; adjust as needed
      ⚠️ Assumption: 50 working weeks per year for annual calculations - Reason: Standard business year accounting for holidays/PTO
    
  


⛶

document.getElementById('fs-btn').addEventListener('click',function(){
  if(!document.fullscreenElement){document.documentElement.requestFullscreen().catch(e=>console.error(e));}
  else{document.exitFullscreen();}
});
document.addEventListener('fullscreenchange',function(){
  document.getElementById('fs-btn').textContent=document.fullscreenElement?'✕':'⛶';
});



---

## 🎉 What You've Got Now

This is the **full interactive version** with:

✅ **Real-time calculations** - Everything updates as you type
✅ **Beautiful visualizations** - 4 interactive Plotly charts showing your ROI data
✅ **3-step workflow** - Team Baseline → Task Inventory → ROI Dashboard
✅ **Add/remove tasks dynamically** - Build your custom task list
✅ **Example data pre-loaded** - Ben's team data ready to customize
✅ **Tool comparison cards** - Visual breakdown by AI tool with payback periods
✅ **Top 10 tasks chart** - See your highest-value opportunities
✅ **Smart recommendations** - Tiered investment strategy based on payback
✅ **Excel export** - Download complete analysis to share with Fawzia

## 🎯 How to Use

1. **Start with Team Baseline** - Update team size and hourly cost
2. **Customize Task Inventory** - Replace example tasks with your real tasks (or keep them as reference)
3. **View ROI Dashboard** - See automatic calculations, charts, and recommendations
4. **Export to Excel** - Download the full report for leadership presentation

The calculator is **fully interactive** - change any number and watch everything update in real-time! 🚀