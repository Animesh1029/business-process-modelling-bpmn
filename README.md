# 🔄 Business Process Modelling — Super-X Company (BPMN / Signavio)

A business process management project modelling the as-is and to-be processes of a fictional manufacturing company (Super-X) using BPMN 2.0 in SAP Signavio — covering Sales, Production, and Procurement end-to-end.

Tools used: SAP Signavio, BPMN 2.0

---

## 📌 Project Overview

This project was completed as part of the Business Intelligence & Process Management MSc programme at HWR Berlin. The goal was to analyse the current (as-is) state of Super-X's core business processes and redesign them into an optimised to-be model that eliminates bottlenecks and improves cross-functional coordination.

---

## 🏭 Processes Modelled

Three interconnected processes were modelled across multiple pools and lanes:

**1. Sales Order Process**
- Retailer order receipt and validation via Central Order System
- Demand vs capacity comparison and product reservation
- Case-dependent order confirmation to retailer
- Roles: Sales System, Central Order System, Sales Chief Dispatcher

**2. Production Planning Process**
- Validated demand received from Sales triggers production planning
- Capacity feasibility check using PRODEX system
- Material requirements sent to Procurement
- Roles: Production System, Production Planner

**3. Procurement Process**
- Continuous quota monitoring with automated risk alerting
- Auto-creation of purchase orders when forecast matches
- Alternative supplier sourcing workflow for exceptions
- ERP/Procurement System integration throughout
- Roles: Procurement Specialist, ERP System, Supplier

---

## 🔁 As-Is vs To-Be

| Aspect | As-Is | To-Be |
|--------|-------|-------|
| Order validation | Manual checks | Automated via Central Order System |
| Procurement trigger | Manual | Auto-PO on forecast match |
| Supplier issues | Reactive | Proactive quota monitoring + alerts |
| Cross-process handoff | Ad hoc | Structured message flows between pools |

---

## 📁 Project Structure

```
bpm-signavio-superx/
├── as-is/
│   └── ASIS_Vyavahare.png        # As-is BPMN model export
├── to-be/
│   └── TOBE_Vyavahare.png        # To-be BPMN model export
├── report/
│   └── process_analysis.pdf      # Analysis and improvement notes
└── README.md
```

---

## 💡 Key Learnings

- Applied BPMN 2.0 constructs including collapsed pools, intermediate events, gateways, and message flows
- Modelled system-to-human and system-to-system interactions across 3 departments
- Identified process inefficiencies in manual order validation and reactive procurement
- Redesigned workflows to reduce exception handling and improve automation coverage

---

## 👤 Author

**Animesh Vyavahare** — MSc Business Intelligence & Process Management, HWR Berlin
📧 animeshvyavahare88@gmail.com
