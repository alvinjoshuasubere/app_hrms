<template>
  <div class="dashboard hr-dashboard hr-reference-final ref-2026-dashboard">
    <Loading v-if="loading"/>
    <div class="ref-workspace">
      <header class="ref-heading">
        <div><h1>Human Resource Dashboard</h1><p>Workforce and plantilla overview</p></div>
        <div class="ref-heading-tools"><button type="button" class="ref-refresh" :disabled="loading" @click="fetchData"><font-awesome-icon icon="sync-alt"/> Refresh</button><label class="ref-search"><font-awesome-icon icon="magnifying-glass"/><input v-model="search" placeholder="Search employees" aria-label="Search employees"/></label></div>
      </header>
      <div v-if="fetchFailed" class="ref-data-alert" role="alert">Some employee data could not be loaded. Refresh to try again.</div>
      <section class="ref-kpis" aria-label="Workforce indicators">
        <article class="ref-card ref-kpi kpi-workforce"><span class="kpi-icon"><font-awesome-icon icon="users"/></span><div><strong>{{formatCount(employees.length)}}</strong><h2>Total Workforce</h2><small>All active employee records</small></div></article>
        <article class="ref-card ref-kpi kpi-permanent"><span class="kpi-icon"><font-awesome-icon icon="briefcase"/></span><div><strong>{{formatCount(permanentCount)}}</strong><h2>Permanent Personnel</h2><small>{{pct(permanentCount,employees.length)}} of workforce</small></div></article>
        <article class="ref-card ref-kpi kpi-plantilla"><span class="kpi-icon"><font-awesome-icon icon="file-alt"/></span><div><strong>{{plantillaAuthorized === null ? '—' : formatCount(plantillaAuthorized)}}</strong><h2>Authorized Plantilla</h2><small>{{plantillaAuthorized === null ? 'No position total available' : 'Approved position total'}}</small></div></article>
        <article class="ref-card ref-kpi kpi-vacant"><span class="kpi-icon"><font-awesome-icon icon="chair"/></span><div><strong>{{vacantPositions === null ? '—' : formatCount(vacantPositions)}}</strong><h2>Vacant Positions</h2><small>{{vacantPositions === null ? 'No vacancy data available' : pct(vacantPositions,plantillaAuthorized)+' of plantilla'}}</small></div></article>
      </section>
      <section class="ref-main-grid">
        <article class="ref-card"><h2>Workforce Composition</h2><div class="ref-chart" ref="statusChart" role="img" aria-label="Employment status distribution chart"></div></article>
        <article class="ref-card"><h2>Gender Distribution</h2><div class="ref-gender-stats"><div class="ref-gender-stat male"><font-awesome-icon icon="male"/><div><strong>{{formatCount(maleCount)}}</strong><small>{{pct(maleCount,employees.length)}}</small></div></div><div class="ref-gender-stat female"><font-awesome-icon icon="female"/><div><strong>{{formatCount(femaleCount)}}</strong><small>{{pct(femaleCount,employees.length)}}</small></div></div></div><div class="ref-gender-track"><span :style="{width:pct(maleCount,employees.length),background:'#277fe5'}"></span><span :style="{width:pct(femaleCount,employees.length),background:'#e6509e'}"></span></div><p v-if="otherGenderCount" class="ref-minor-note">{{otherGenderCount}} records have another or unspecified gender</p></article>
        <article class="ref-card"><h2>Age Distribution</h2><div class="ref-chart" ref="ageChart" role="img" aria-label="Age distribution chart"></div></article>
        <article class="ref-card"><h2>Plantilla Position Monitoring</h2><div class="plantilla-content"><div class="plantilla-donut" :style="plantillaFillStyle"><div><strong>{{plantillaFillPercent === null ? '—' : plantillaFillPercent.toFixed(1)+'%'}}</strong><span>Filled</span></div></div><div class="plantilla-details"><div><font-awesome-icon icon="briefcase"/><span>Authorized Positions</span><strong>{{plantillaAuthorized === null ? '—' : formatCount(plantillaAuthorized)}}</strong></div><div><font-awesome-icon icon="check-circle"/><span>Filled Positions</span><strong>{{plantillaFilled === null ? '—' : formatCount(plantillaFilled)}}</strong></div><div><font-awesome-icon icon="chair"/><span>Vacant Positions</span><strong>{{vacantPositions === null ? '—' : formatCount(vacantPositions)}}</strong></div></div></div><p v-if="plantillaAuthorized === null" class="ref-minor-note">Authorized and vacant position totals require a plantilla position source. Personnel counts are not treated as authorized positions.</p></article>
        <article class="ref-card"><h2>Workforce by Department <small>(Top Offices)</small></h2><div class="ref-chart" ref="deptChart" role="img" aria-label="Employees by department chart"></div></article>
        <article class="ref-card ref-quick"><h2><font-awesome-icon icon="bolt"/> Quick Access</h2><div class="ref-quick-grid">
          <nuxt-link to="/employees" class="quick-blue"><font-awesome-icon icon="users"/><span>Employee<br/>Records</span></nuxt-link>
          <nuxt-link to="/employees" class="quick-green"><font-awesome-icon icon="briefcase"/><span>Plantilla<br/>Management</span></nuxt-link>
          <nuxt-link to="/employees" class="quick-purple"><font-awesome-icon icon="search"/><span>Recruitment<br/>&amp; Selection</span></nuxt-link>
          <nuxt-link to="/employees" class="quick-yellow"><font-awesome-icon icon="calendar-alt"/><span>Attendance<br/>&amp; Leave</span></nuxt-link>
          <nuxt-link to="/employees" class="quick-pink"><font-awesome-icon icon="chart-bar"/><span>Performance<br/>(SPMS)</span></nuxt-link>
          <a href="#retirement-section" class="quick-cyan"><font-awesome-icon icon="hourglass-half"/><span>Retirement<br/>Planning</span></a>
        </div><p class="ref-minor-note">Unconfigured modules open Employee Records.</p></article>
      </section>
      <section class="ref-card ref-indicators"><h2>Key HR Indicators</h2><div class="ref-indicator"><font-awesome-icon icon="graduation-cap"/><div><strong>Educational Attainment</strong><span>{{educationPercent === null ? 'Data unavailable' : "Bachelor's and above: "+educationPercent.toFixed(1)+'%'}}</span></div></div><div class="ref-indicator"><font-awesome-icon icon="layer-group"/><div><strong>Position Classification</strong><span>{{positionClassificationSummary}}</span></div></div><div class="ref-indicator"><font-awesome-icon icon="users"/><div><strong>Retirement Profile</strong><span>Due within 5 years: {{retirementFiveYears.length}} ({{pct(retirementFiveYears.length,employees.length)}})</span></div></div></section>
      <section class="ref-detail-grid" id="retirement-section">
        <article class="ref-card"><h2>Birthdays Today <span class="ref-count">{{birthdayToday.length}}</span></h2><div class="ref-list"><table v-if="filteredToday.length"><thead><tr><th>Employee</th><th>Department</th><th>Age</th></tr></thead><tbody><tr v-for="e in filteredToday" :key="e.empid"><td>{{e.fullname}}</td><td>{{e.deptdesc}}</td><td>{{e.age}}</td></tr></tbody></table><p v-else class="ref-empty">No matching birthdays today</p></div></article>
        <article class="ref-card"><h2>Upcoming Retirement <span class="ref-count">{{upcomingRetirement.length}}</span></h2><div class="ref-list"><table v-if="filteredRetirement.length"><thead><tr><th>Employee</th><th>Department</th><th>Age 65</th></tr></thead><tbody><tr v-for="e in filteredRetirement" :key="e.empid"><td>{{e.fullname}}</td><td>{{e.deptdesc}}</td><td>{{formatDate(e.retirementDate)}}</td></tr></tbody></table><p v-else class="ref-empty">No matching upcoming retirement records</p></div></article>
      </section>
    </div>
  </div>
</template>
<script>
import axios from "axios";
import * as echarts from "echarts";
import Loading from "@/components/LoadingOverlay/Loadings";

const palette = ["#2fa070","#2989e6","#f5a12a","#7c56c8","#62b1ea","#a6c8f4"];

export default {
  components: { Loading },
  head() {
    return {
      meta: [
        { hid: "description", name: "description", content: "HR Dashboard" },
      ],
    };
  },
  data() {
    return {
      loading: true,
      search: "",
      previousSnapshot: null,
      comparisonDate: "",
      fetchFailed: false,
      employees: [],
      departments: [],
      birthdayToday: [],
      currentDate: "",
      retireesLimit: 10,
      retireesExpanded: false,
      charts: [],
      mostTenured: null,
      tenureLoading: true,
      tenureHydrating: false,
      tenureHydrated: 0,
      tenureTotal: 0,
      _tenureRun: 0,
    };
  },
  computed: {
    permanentCount() { return this.employees.filter(e => /permanent/i.test(String(e.EmploymentStatus||""))).length; },
    maleCount() { return this.employees.filter(e => /^(male|m)$/i.test(String(e.genderdesc||"").trim())).length; },
    femaleCount() { return this.employees.filter(e => /^(female|f)$/i.test(String(e.genderdesc||"").trim())).length; },
    otherGenderCount() { return Math.max(0,this.employees.length-this.maleCount-this.femaleCount); },
    // No position masterlist endpoint currently exists on the dashboard.
    // Never infer authorized posts from employee counts.
    plantillaAuthorized() { return null; },
    plantillaFilled() { return null; },
    vacantPositions() { return null; },
    plantillaFillPercent() { return this.plantillaAuthorized > 0 ? this.plantillaFilled / this.plantillaAuthorized * 100 : null; },
    plantillaFillStyle() { return {background:this.plantillaFillPercent === null ? 'conic-gradient(#dbe4ef 0 100%)' : 'conic-gradient(#39a546 '+this.plantillaFillPercent+'%,#e5ebf3 0)'}; },
    retirementFiveYears() { const now=new Date(),limit=new Date(now.getFullYear()+5,now.getMonth(),now.getDate());return this.employees.filter(e=>{if(!e.birthdate)return false;const d=new Date(e.birthdate);if(Number.isNaN(d.getTime()))return false;const retirement=new Date(d.getFullYear()+65,d.getMonth(),d.getDate());return retirement>=now&&retirement<=limit;}); },
    educationPercent() { return null; },
    positionClassificationSummary() { return 'Classification data unavailable'; },

    kpiItems() {
      return [{key:"employees",label:"Total employees",value:this.employees.length},{key:"departments",label:"Departments",value:this.departments.length},{key:"birthdays",label:"Birthdays today",value:this.birthdayToday.length},{key:"retirement",label:"Upcoming retirement",value:this.upcomingRetirement.length}];
    },
    upcomingRetirement() {
      const now = new Date();
      return this.retirees.map(e => {
        const b = new Date(e.birthdate);
        const date = new Date(b.getFullYear()+65,b.getMonth(),b.getDate());
        return {...e, retirementDate:date};
      }).filter(e=>e.retirementDate >= new Date(now.getFullYear(),now.getMonth(),now.getDate())).sort((a,b)=>a.retirementDate-b.retirementDate);
    },
    filteredToday() { return this.filterPeople(this.birthdayToday); },
    filteredRetirement() { return this.filterPeople(this.upcomingRetirement); },
    activeCount() {
      return this.employees.filter((e) => !e.isseparated && e.EmploymentStatus)
        .length;
    },
    averageAge() {
      const ages = this.employees
        .map((e) => this.calcAge(e.birthdate))
        .filter((a) => a > 0 && a < 120);
      return ages.length
        ? Math.round((ages.reduce((a, b) => a + b, 0) / ages.length) * 10) / 10
        : 0;
    },
    attentionCount() {
      return this.birthdayToday.length + this.retirees.length;
    },
    dominantGender() {
      return this.topKey(
        this.countBy(this.employees, (e) => e.genderdesc || "Unknown"),
        "No data"
      );
    },
    dominantGenderCount() {
      const map = this.countBy(
        this.employees,
        (e) => e.genderdesc || "Unknown"
      );
      return map[this.dominantGender] || 0;
    },
    dominantEmployment() {
      return this.topKey(
        this.countBy(this.employees, (e) => e.EmploymentStatus || "Unknown"),
        "No data"
      );
    },
    dominantEmploymentCount() {
      const map = this.countBy(
        this.employees,
        (e) => e.EmploymentStatus || "Unknown"
      );
      return map[this.dominantEmployment] || 0;
    },
    retirees() {
      return this.employees
        .filter((e) => {
          if (
            e.EmploymentStatus !== "Permanent" &&
            e.EmploymentStatus !== "Co-terminous" &&
            e.EmploymentStatus !== "Casual"
          )
            return false;
          const age = this.calcAge(e.birthdate);
          return age >= 60 && age <= 65;
        })
        .map((e) => ({ ...e, age: this.calcAge(e.birthdate) }))
        .sort((a, b) => {
          if (a.age !== b.age) return b.age - a.age;
          const da = new Date(a.birthdate),
            db = new Date(b.birthdate);
          return da.getMonth() - db.getMonth() || da.getDate() - db.getDate();
        });
    },
    tenureBrackets() {
      const rows = this.employees.filter((e) => e.datehired);
      if (!rows.length) return [];
      const make = (key, label, min, max, color) => {
        const items = rows.filter((e) => {
          const m = this.tenureMonths(e.datehired);
          return m >= min && m < max;
        });
        return {
          key,
          label,
          count: items.length,
          pct: Math.round((items.length * 100) / rows.length),
          color,
        };
      };
      return [
        make("20_plus", "20+ years", 240, Infinity, "#f59e0b"),
        make("15_19", "15–19 yrs", 180, 240, "#2563eb"),
        make("10_14", "10–14 yrs", 120, 180, "#38bdf8"),
        make("5_9", "5–9 yrs", 60, 120, "#22c55e"),
        make("under5", "Under 5 yrs", 0, 60, "#94a3b8"),
      ];
    },
    displayRetirees() {
      return this.retireesExpanded
        ? this.retirees
        : this.retirees.slice(0, this.retireesLimit);
    },
    upcomingBirthdays() {
      const now = new Date(),
        today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      return this.employees
        .map((e) => {
          if (!e.birthdate) return null;
          const birth = new Date(e.birthdate);
          if (Number.isNaN(birth.getTime())) return null;
          let date = new Date(
            now.getFullYear(),
            birth.getMonth(),
            birth.getDate()
          );
          if (date < today)
            date = new Date(
              now.getFullYear() + 1,
              birth.getMonth(),
              birth.getDate()
            );
          const daysUntil = Math.round((date - today) / 86400000);
          if (daysUntil < 1 || daysUntil > 30) return null;
          return { ...e, daysUntil, nextAge: this.calcAge(e.birthdate) + 1 };
        })
        .filter(Boolean)
        .sort((a, b) => a.daysUntil - b.daysUntil)
        .slice(0, 12);
    },
  },
  created() {
    const d = new Date();
    const months = [
        "Jan",
        "Feb",
        "Mar",
        "Apr",
        "May",
        "Jun",
        "Jul",
        "Aug",
        "Sep",
        "Oct",
        "Nov",
        "Dec",
      ],
      days = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"];
    this.currentDate = `${days[d.getDay()]}, ${
      months[d.getMonth()]
    } ${d.getDate()}, ${d.getFullYear()}`;
    this.fetchData();
  },
  mounted() { window.addEventListener("resize", this.resizeCharts); },
  beforeDestroy() {
    window.removeEventListener("resize", this.resizeCharts);
    this.charts.forEach((chart) => {
      try {
        chart.dispose();
      } catch (e) {}
    });
    this.charts = [];
  },
  methods: {
    formatCount(value) { return Number(value||0).toLocaleString("en-US"); },
    pct(value,total) { return total ? (100*value/total).toFixed(1)+"%" : "0%"; },
    trend(key) {
      if (!this.previousSnapshot || this.fetchFailed) return null;
      const previous=this.previousSnapshot.values[key];
      const current=this.kpiItems.find(i=>i.key===key).value;
      if (!Number.isFinite(previous) || previous===0) return previous===0 && current===0 ? 0 : null;
      return (current-previous)/previous*100;
    },
    trendFromZero(key) {
      return !this.fetchFailed && this.previousSnapshot && this.previousSnapshot.values[key]===0 && this.kpiItems.find(i=>i.key===key).value>0;
    },
    trendClass(key) {
      if(this.trendFromZero(key)) return "higher";
      const n=this.trend(key);
      return n===null || n===0 ? "neutral" : n>0 ? "higher" : "lower";
    },
    saveComparisonSnapshot() {
      if (this.fetchFailed) return;
      try {
        const key="hrms-dashboard-daily-v1";
        const stored=JSON.parse(localStorage.getItem(key)||"{}");
        const values=this.kpiItems.reduce((o,i)=>{o[i.key]=i.value;return o;},{});
        let latest=stored.latest;
        if(!latest) {
          const prior=Object.keys(stored).filter(d=>/^\d{4}-\d{2}-\d{2}$/.test(d)).sort().pop();
          if(prior) latest={values:stored[prior],at:prior};
        }
        const changed=latest && Object.keys(values).some(k=>values[k]!==latest.values[k]);
        const baseline=changed ? latest : stored.baseline || null;
        const current=(!latest || changed) ? {values,at:new Date().toISOString()} : latest;
        this.previousSnapshot=baseline;
        this.comparisonDate=baseline ? new Date(baseline.at).toLocaleString() : "";
        localStorage.setItem(key,JSON.stringify({latest:current,baseline}));
      } catch(e) { this.previousSnapshot=null; this.comparisonDate=""; }
    },
    filterPeople(rows) {
      const q=this.search.trim().toLowerCase();
      return rows.filter(e=>[e.fullname,e.deptdesc,e.empno].some(v=>String(v||"").toLowerCase().includes(q)));
    },
    countBy(items, getter) {
      return items.reduce((map, item) => {
        const key = getter(item);
        map[key] = (map[key] || 0) + 1;
        return map;
      }, {});
    },
    topKey(map, fallback) {
      const keys = Object.keys(map);
      return keys.length ? keys.sort((a, b) => map[b] - map[a])[0] : fallback;
    },
    goEmployees() {
      this.$router.push("/employees");
    },
    async fetchData() {
      this.loading = true;
      this.fetchFailed = false;
      try {
        await Promise.all([this.fetchEmployees(), this.fetchDepartments()]);
        this.$nextTick(() => {
          this.processBirthdays();
          this.saveComparisonSnapshot();
          this.buildCharts();
        });
      } catch (e) {
        console.error("Dashboard fetch error:", e);
      } finally {
        this.loading = false;
      }
    },
    async fetchEmployees() {
      try {
        const res = await axios({
          method: "GET",
          url: `${this.$axios.defaults.baseURL}/employees/get-all`,
          params: { text: "", IsSeparated: 0 },
        });
        const payload = res.data;
        if (Array.isArray(payload)) this.employees = payload;
        else if (payload && Array.isArray(payload.data))
          this.employees = payload.data;
        else if (payload && Array.isArray(payload.items))
          this.employees = payload.items;
        else { this.fetchFailed = true; this.employees = []; }
      } catch (e) {
        this.fetchFailed = true;
        console.error("Error fetching employees:", e);
        this.employees = [];
      }
    },
    async fetchDepartments() {
      try {
        const res = await axios({
          method: "GET",
          url: `${this.$axios.defaults.baseURL}/file-maintenance/department/get-all`,
        });
        const payload=res.data;
        if(Array.isArray(payload)) this.departments=payload;
        else if(payload && Array.isArray(payload.data)) this.departments=payload.data;
        else if(payload && Array.isArray(payload.items)) this.departments=payload.items;
        else {this.fetchFailed=true;this.departments=[];}
      } catch (e) {
        this.fetchFailed = true;
        console.error("Error fetching departments:", e);
        this.departments = [];
      }
    },
    processBirthdays() {
      const now = new Date();
      this.birthdayToday = this.employees
        .filter((e) => {
          if (!e.birthdate) return false;
          const d = new Date(e.birthdate);
          return (
            !Number.isNaN(d.getTime()) &&
            d.getMonth() === now.getMonth() &&
            d.getDate() === now.getDate()
          );
        })
        .map((e) => ({ ...e, age: this.calcAge(e.birthdate) }));
    },
    calcAge(value) {
      if (!value) return 0;
      const birth = new Date(value);
      if (Number.isNaN(birth.getTime())) return 0;
      const today = new Date();
      let age = today.getFullYear() - birth.getFullYear();
      const month = today.getMonth() - birth.getMonth();
      if (month < 0 || (month === 0 && today.getDate() < birth.getDate()))
        age--;
      return age;
    },
    isDatePassed(value) {
      if (!value) return false;
      const d = new Date(value),
        today = new Date();
      return (
        d.getMonth() < today.getMonth() ||
        (d.getMonth() === today.getMonth() && d.getDate() <= today.getDate())
      );
    },
    formatDate(value) {
      if (!value) return "—";
      const d = new Date(value);
      return Number.isNaN(d.getTime())
        ? "—"
        : d.toLocaleDateString("en-US", {
            month: "short",
            day: "numeric",
            year: "numeric",
          });
    },
    formatMonthDay(value) {
      if (!value) return "—";
      const d = new Date(value);
      return Number.isNaN(d.getTime())
        ? "—"
        : d.toLocaleDateString("en-US", { month: "short", day: "numeric" });
    },
    chartBaseOption() {
      return {
        animation: true,
        animationDuration: 900,
        animationDurationUpdate: 700,
        animationEasing: "cubicOut",
        animationEasingUpdate: "cubicInOut",
        textStyle: { fontFamily: "Segoe UI, Arial, sans-serif" },
        tooltip: {
          backgroundColor: "#fff",
          borderColor: "#e2e8f0",
          borderWidth: 1,
          padding: [10, 14],
          textStyle: { color: "#1d4ed8", fontSize: 12 },
          extraCssText:
            "box-shadow:0 10px 30px rgba(15,64,120,.12);border-radius:10px;",
        },
      };
    },
    initChart(ref) {
      if (!this.$refs[ref]) return null;
      const chart = echarts.init(this.$refs[ref]);
      this.charts.push(chart);
      return chart;
    },
    buildCharts() {
      this.charts.forEach((c) => {
        try {
          c.dispose();
        } catch (e) {}
      });
      this.charts = [];
      this.buildStatusChart();
      this.buildGenderChart();
      this.buildDeptChart();
      this.buildAdditionalCharts();
      this.$nextTick(() => this.resizeCharts());
    },
    resizeCharts() {
      this.charts.forEach((c) => {
        try {
          c.resize();
        } catch (e) {}
      });
    },
    buildAdditionalCharts() {
      const ages = this.employees.map(e => this.calcAge(e.birthdate)).filter(a => a > 0 && a < 120);
      const groups = ["Under 25","25–34","35–44","45–54","55–59","60+"];
      const counts = [0,0,0,0,0,0];
      ages.forEach(a => counts[a<25?0:a<35?1:a<45?2:a<55?3:a<60?4:5]++);
      const months = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
      const birthdays = Array(12).fill(0);
      this.employees.forEach(e => { if (!e.birthdate) return; const d = new Date(e.birthdate); if (!Number.isNaN(d.getTime())) birthdays[d.getMonth()]++; });
      const map = this.countBy(this.employees, e => e.EmploymentStatus || "Unknown");
      const types = Object.keys(map).sort((a,b)=>map[b]-map[a]);
      const bar = (ref, labels, values, color, horizontal=false) => {
        const chart=this.initChart(ref); if(!chart)return;
        const category={type:"category",data:labels,axisTick:{show:false},axisLabel:{color:"#64748b",interval:0,overflow:"truncate",width:100},axisLine:{lineStyle:{color:"#e2e8f0"}}};
        const value={type:"value",minInterval:1,splitLine:{lineStyle:{color:"#e2e8f0"}}};
        chart.setOption({...this.chartBaseOption(),tooltip:{trigger:"axis",axisPointer:{type:"shadow"}},grid:{left:12,right:24,top:20,bottom:12,containLabel:true},xAxis:horizontal?value:category,yAxis:horizontal?{...category,inverse:true}:value,series:[{type:"bar",data:values,barMaxWidth:36,itemStyle:{color,borderRadius:horizontal?[0,5,5,0]:[5,5,0,0]}}]});
      };
      const ageChart=this.initChart("ageChart");
      if(ageChart) ageChart.setOption({...this.chartBaseOption(),tooltip:{trigger:"axis",axisPointer:{type:"shadow"}},grid:{top:6,right:65,bottom:14,left:10,containLabel:true},xAxis:{type:"value",minInterval:1,axisLabel:{color:"#60718b"},splitLine:{lineStyle:{color:"#edf1f7"}}},yAxis:{type:"category",inverse:true,data:groups,axisTick:{show:false},axisLine:{show:false},axisLabel:{color:"#0e2244",fontSize:11}},series:[{type:"bar",barMaxWidth:21,data:counts,itemStyle:{color:"#438af2",barBorderRadius:[0,5,5,0]},label:{show:true,position:"right",color:"#18274a",formatter:p=>p.value+" ("+(ages.length?Math.round(p.value/ages.length*100):0)+"%)"}}]});
      bar("typeChart",types,types.map(k=>map[k]),"#3b82f6",true);
      const chart=this.initChart("birthdayChart");
      if(chart)chart.setOption({...this.chartBaseOption(),tooltip:{trigger:"axis"},grid:{left:12,right:20,top:20,bottom:12,containLabel:true},xAxis:{type:"category",data:months,axisLabel:{color:"#64748b"}},yAxis:{type:"value",minInterval:1,splitLine:{lineStyle:{color:"#e2e8f0"}}},series:[{type:"line",data:birthdays,smooth:true,symbolSize:6,lineStyle:{color:"#1d4ed8",width:3},itemStyle:{color:"#1d4ed8"},areaStyle:{color:"#dbeafe"}}]});
    },
    buildStatusChart() {
      const map = this.countBy(
          this.employees,
          (e) => e.EmploymentStatus || "Unknown"
        ),
        keys = Object.keys(map),
        vals = Object.values(map),
        total = vals.reduce((a, b) => a + b, 0),
        chart = this.initChart("statusChart");
      if (!chart) return;
      chart.setOption({
        ...this.chartBaseOption(),
        tooltip: {
          ...this.chartBaseOption().tooltip,
          trigger: "item",
          formatter: (p) =>
            `<div style="font-weight:700;margin-bottom:4px">${p.name}</div><div>${p.value} employees &nbsp; <b>${p.percent}%</b></div>`,
        },
        legend: {
          bottom: 8,
          left: "center",
          width: "90%",
          textStyle: { fontSize: 11, color: "#64748b", fontWeight: 600 },
          icon: "circle",
          itemWidth: 8,
          itemHeight: 8,
          itemGap: 14,
        },
        series: [
          {
            type: "pie",
            radius: ["51%", "76%"],
            center: ["50%", "45%"],
            itemStyle: { borderRadius: 8, borderColor: "#fff", borderWidth: 4 },
            label: {
              show: true,
              formatter: "{d}%",
              fontSize: 11,
              fontWeight: 800,
              color: "#0f172a",
            },
            labelLine: {
              length: 8,
              length2: 6,
              lineStyle: { color: "#93b4d8" },
            },
            emphasis: {
              scale: true,
              scaleSize: 5,
              label: {
                show: true,
                fontSize: 14,
                fontWeight: 800,
                color: "#1d4ed8",
              },
            },
            data: keys.map((k, i) => ({
              name: k,
              value: map[k],
              itemStyle: { color: palette[i % palette.length] },
            })),
          },
        ],
        graphic: [
          {
            type: "group",
            left: "center",
            top: "41%",
            children: [
              {
                type: "text",
                left: "center",
                top: -10,
                style: {
                  text: `${total}`,
                  fill: "#1d4ed8",
                  fontSize: 27,
                  fontWeight: 800,
                  textAlign: "center",
                },
              },
              {
                type: "text",
                left: "center",
                top: 25,
                style: {
                  text: "EMPLOYEES",
                  fill: "#94a3b8",
                  fontSize: 9,
                  fontWeight: 700,
                  textAlign: "center",
                },
              },
            ],
          },
        ],
      });
    },
    buildGenderChart() {
      const map = this.countBy(
          this.employees,
          (e) => e.genderdesc || "Unknown"
        ),
        keys = Object.keys(map),
        total = Object.values(map).reduce((a, b) => a + b, 0),
        chart = this.initChart("genderChart");
      if (!chart) return;
      chart.setOption({
        ...this.chartBaseOption(),
        tooltip: {
          ...this.chartBaseOption().tooltip,
          trigger: "item",
          formatter: (p) =>
            `<div style="font-weight:700;margin-bottom:4px">${p.name}</div><div>${p.value} employees &nbsp; <b>${p.percent}%</b></div>`,
        },
        legend: {
          bottom: 8,
          left: "center",
          textStyle: { fontSize: 11, color: "#55708f", fontWeight: 600 },
          icon: "circle",
          itemWidth: 8,
          itemHeight: 8,
          itemGap: 18,
        },
        series: [
          {
            type: "pie",
            radius: ["55%", "76%"],
            center: ["50%", "45%"],
            itemStyle: { borderRadius: 8, borderColor: "#fff", borderWidth: 4 },
            label: {
              show: true,
              formatter: "{b}\n{d}%",
              fontSize: 11,
              fontWeight: 800,
              color: "#234a78",
              lineHeight: 16,
            },
            labelLine: {
              length: 8,
              length2: 6,
              lineStyle: { color: "#93b4d8" },
            },
            emphasis: {
              scale: true,
              scaleSize: 5,
              label: {
                show: true,
                fontSize: 13,
                fontWeight: 800,
                color: "#0b5ed7",
              },
            },
            data: keys.map((k, i) => ({
              name: k,
              value: map[k],
              itemStyle: {
                color:
                  ["#1d4ed8", "#bda3ff", "#efe8ff"][i] ||
                  palette[i % palette.length],
              },
            })),
          },
        ],
        graphic: [
          {
            type: "group",
            left: "center",
            top: "41%",
            children: [
              {
                type: "text",
                left: "center",
                top: -10,
                style: {
                  text: `${total}`,
                  fill: "#123b6d",
                  fontSize: 30,
                  fontWeight: 800,
                  textAlign: "center",
                },
              },
              {
                type: "text",
                left: "center",
                top: 25,
                style: {
                  text: "EMPLOYEES",
                  fill: "#7a94b0",
                  fontSize: 9,
                  fontWeight: 700,
                  textAlign: "center",
                },
              },
            ],
          },
        ],
      });
    },
    buildDeptChart() {
      const map=this.countBy(this.employees,e=>e.deptdesc||"Unassigned");
      const sorted=Object.keys(map).sort((a,b)=>map[b]-map[a]);
      const top=sorted.slice(0,6);
      if(sorted.length>6)top.push("Other Offices");
      const values=top.map(k=>k==="Other Offices"?sorted.slice(6).reduce((n,d)=>n+map[d],0):map[k]);
      const chart=this.initChart("deptChart");
      if(!chart)return;
      chart.setOption({...this.chartBaseOption(),tooltip:{trigger:"axis",axisPointer:{type:"shadow"}},grid:{top:4,right:55,bottom:16,left:12,containLabel:true},xAxis:{type:"value",minInterval:1,axisLabel:{color:"#64748b"},splitLine:{lineStyle:{color:"#edf1f7"}}},yAxis:{type:"category",inverse:true,data:top,axisTick:{show:false},axisLine:{show:false},axisLabel:{color:"#10234b",fontSize:11,width:118,overflow:"truncate"}},series:[{type:"bar",barMaxWidth:20,data:values,itemStyle:{color:"#3a9bec",barBorderRadius:[0,3,3,0]},label:{show:true,position:"right",color:"#14284e",fontWeight:700}}]});
    },
  },
};
</script>
<style scoped>
.ref-2026-dashboard{position:static!important;transform:none!important;inset:auto!important;width:100%!important;max-width:none!important;height:auto!important;max-height:none!important;overflow:visible!important;background:#f5f9ff!important}
.ref-workspace{width:100%;max-width:1600px;margin:auto;padding:16px;color:#10204b;font-family:Arial,"Segoe UI",sans-serif}
.ref-heading{display:flex;align-items:center;justify-content:space-between;gap:18px;margin-bottom:15px}.ref-heading h1{font-size:20px;font-weight:800;margin:0;color:#102352}.ref-heading p{font-size:12px;color:#677998;margin:3px 0 0}.ref-heading-tools{display:flex;gap:10px;align-items:center}.ref-refresh{background:#1d62c3;color:white;border:0;border-radius:9px;padding:9px 13px;font-size:12px;cursor:pointer}.ref-refresh:disabled{opacity:.5}.ref-search{display:flex;align-items:center;gap:8px;border:1px solid #d8e3f1;background:#fff;border-radius:9px;padding:8px 12px;margin:0}.ref-search input{border:0;outline:0;min-width:190px;font:inherit;font-size:12px}.ref-data-alert{padding:12px;border:1px solid #f7ca85;background:#fffbeb;border-radius:9px;margin-bottom:12px}
.ref-kpis{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:15px;margin-bottom:15px}.ref-card{min-width:0;background:#fff!important;border:1px solid #d3dfed!important;border-radius:14px;box-shadow:0 3px 9px rgba(22,58,111,.08);padding:16px}.ref-kpi{display:flex;gap:15px;align-items:center;padding:14px 18px;min-height:108px}.ref-kpi .kpi-icon{flex:0 0 56px;width:56px;height:56px;display:flex;align-items:center;justify-content:center;border-radius:50%;font-size:25px;color:#fff}.ref-kpi strong{display:block;font-size:34px;line-height:1.08;letter-spacing:-1px}.ref-kpi h2{font-size:14px;margin:2px 0 1px;font-weight:800;line-height:1.2}.ref-kpi small{display:block;color:#435576;font-size:11px;line-height:1.25}.kpi-workforce{background:linear-gradient(125deg,#fff,#deefff)!important;border-color:#bad9f7!important}.kpi-workforce strong{color:#0a2b75}.kpi-workforce .kpi-icon{background:linear-gradient(140deg,#56b7f4,#034ca5)}.kpi-permanent{background:linear-gradient(125deg,#fff,#dbf5ee)!important;border-color:#b6e6d4!important}.kpi-permanent strong{color:#037653}.kpi-permanent .kpi-icon{background:linear-gradient(140deg,#70cd97,#129065)}.kpi-plantilla{background:linear-gradient(125deg,#fff,#eee8fe)!important;border-color:#d6cafa!important}.kpi-plantilla strong{color:#6531aa}.kpi-plantilla .kpi-icon{background:linear-gradient(140deg,#bc91ef,#7132b0)}.kpi-vacant{background:linear-gradient(125deg,#fff,#fff0d9)!important;border-color:#f8ddac!important}.kpi-vacant strong{color:#e36b0a}.kpi-vacant .kpi-icon{background:linear-gradient(140deg,#ffb846,#f57911)}
.ref-main-grid{display:grid;grid-template-columns:1.08fr 1fr 1fr;gap:15px;margin-bottom:15px}.ref-main-grid>.ref-card{min-height:220px}.ref-card h2{font-size:15px;font-weight:800;margin:0 0 12px;color:#10204b}.ref-card h2 small{font-weight:500;color:#64748b;font-size:11px}.ref-chart{width:100%;height:190px}.ref-gender-stats{display:flex;align-items:center;justify-content:space-around;gap:12px;min-height:128px}.ref-gender-stat{display:flex;align-items:center;gap:12px}.ref-gender-stat svg{font-size:55px}.ref-gender-stat strong{font-size:27px;display:block;line-height:1.1}.ref-gender-stat small{display:block;font-weight:600}.ref-gender-stat.male{color:#2675f5}.ref-gender-stat.female{color:#df4fa0}.ref-gender-track{display:flex;height:20px;border-radius:7px;overflow:hidden;background:#eaf0f8;margin-top:4px}.ref-gender-track span{height:100%;display:block}.ref-minor-note{font-size:10px;color:#6b7891;margin:8px 0 0;line-height:1.4}
.plantilla-content{display:flex;align-items:center;gap:13px;min-height:150px}.plantilla-donut{flex:0 0 125px;width:125px;height:125px;border-radius:50%;display:flex;align-items:center;justify-content:center}.plantilla-donut>div{background:#fff;border-radius:50%;width:91px;height:91px;display:flex;flex-direction:column;align-items:center;justify-content:center}.plantilla-donut strong{font-size:22px;color:#10204b}.plantilla-donut span{font-size:11px;color:#67748d}.plantilla-details{flex:1;min-width:0}.plantilla-details>div{display:flex;align-items:center;gap:7px;border:1px solid #dce5f0;border-radius:7px;padding:7px;margin:5px 0;font-size:11px}.plantilla-details svg{color:#178b57}.plantilla-details>div:last-child svg{color:#e8701c}.plantilla-details span{flex:1;min-width:0}.plantilla-details strong{font-size:13px}.ref-quick h2 svg{color:#168bdf}.ref-quick-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px}.ref-quick-grid a{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:7px;padding:12px 4px;border-radius:11px;text-align:center;color:#10204b;text-decoration:none;font-size:11px;line-height:1.22;min-height:75px}.ref-quick-grid a:hover{filter:brightness(.96)}.ref-quick-grid svg{font-size:25px}.quick-blue{background:#e0f0fe}.quick-blue svg{color:#1581d5}.quick-green{background:#def6ec}.quick-green svg{color:#299e70}.quick-purple{background:#ece5fc}.quick-purple svg{color:#9a62d4}.quick-yellow{background:#fff3d7}.quick-yellow svg{color:#eeb22b}.quick-pink{background:#ffe4ee}.quick-pink svg{color:#d14b95}.quick-cyan{background:#dbf6fb}.quick-cyan svg{color:#119ab0}
.ref-indicators{display:grid;grid-template-columns:1.1fr 1fr 1fr 1fr;gap:10px;align-items:center;margin-bottom:15px;padding:15px 18px}.ref-indicators h2{margin:0}.ref-indicator{display:flex;gap:10px;align-items:center;padding:5px 10px;border-left:1px solid #d7e1ed}.ref-indicator svg{font-size:26px;color:#278ddb}.ref-indicator strong{font-size:11px;display:block}.ref-indicator span{font-size:10px;display:block;color:#445675;line-height:1.4}.ref-detail-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:15px}.ref-list{max-height:245px;overflow:auto}.ref-list table{width:100%;border-collapse:collapse;font-size:12px}.ref-list th,.ref-list td{padding:9px 6px;text-align:left;border-bottom:1px solid #edf1f6}.ref-list th{color:#65758e}.ref-count{font-size:11px;color:#1a6dc5;background:#e7f2fd;border-radius:20px;padding:3px 8px}.ref-empty{text-align:center;font-size:12px;color:#718099;padding:24px}
@media(max-width:1150px){.ref-kpis{grid-template-columns:repeat(2,minmax(0,1fr))}.ref-main-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.ref-indicators{grid-template-columns:repeat(2,minmax(0,1fr))}.ref-indicators h2{grid-column:1/-1}}
@media(max-width:720px){.ref-workspace{padding:12px}.ref-heading{align-items:flex-start;flex-direction:column}.ref-heading-tools{width:100%;flex-wrap:wrap}.ref-search{flex:1}.ref-search input{min-width:100px}.ref-main-grid,.ref-detail-grid{grid-template-columns:1fr}.ref-kpi{padding:12px;gap:10px;min-height:100px}.ref-kpi .kpi-icon{flex-basis:44px;height:44px;width:44px;font-size:20px}.ref-kpi strong{font-size:27px}.ref-kpi h2{font-size:12px}.ref-kpi small{font-size:10px}.ref-indicators{grid-template-columns:1fr}.ref-indicators h2{grid-column:auto}.ref-indicator{border-left:0;border-top:1px solid #d7e1ed;padding:10px 0}}
</style>
