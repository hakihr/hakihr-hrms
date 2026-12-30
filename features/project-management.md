# Project and client management with time tracking

Agencies often know what they billed but not what the work took. HakiHR puts clients, projects, tasks and clocked hours together, so the answer is there without a timesheet hunt.

![List of client projects with client, weekly hours and team](../images/client-projects-list.jpg)

## How the pieces connect

```mermaid
flowchart LR
  B[Bid won] --> P[Project]
  C[Client] --> P
  P --> T[Tasks]
  T --> H[Hours from the clock]
  H --> R[Reports by client]
  E[Expenses] --> R
```

## What you can do

- **Clients:** contacts, rates, files and projects on one page.
- **Projects:** hourly or fixed price; paid once, weekly or monthly. Rate changes are kept.
- **Tasks:** list or board, checklists, due dates, comments, and queues for a team such as IT.
- **Money:** income, expenses and what is left for each client before salaries, in several currencies.
- **Bids:** jobs found, bids sent, client calls and wins. A win becomes a project.
- **Vault:** shared logins of a project. Showing one needs a code and is recorded.

## Good to know before you choose it

- It does not send invoices to your clients. Use your accounting tool for that.
- Clients cannot sign in.
- It is not a Gantt chart tool. It is best for work measured in tasks and hours.

## Plans

Tasks are in every plan. Clients, projects, spend, bids and the vault start with Growth. [Compare plans](../PLANS.md).

## Questions

**Can people see only their own clients?** Yes. People see the clients and projects they work on.

**Does it connect to GitHub or Jira?** Their updates can come to a chat group, on Growth and up.

---

More: [Projects on hakihr.in](https://hakihr.in/features/projects) · [Projects help](https://hakihr.in/help/delivery-projects) · [Time tracking](employee-time-tracking.md) · [All features](../README.md#what-hakihr-does)
