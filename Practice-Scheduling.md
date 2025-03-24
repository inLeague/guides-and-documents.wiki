(This guide is under construction during the Spring of 2025 while the practice scheduler is being developed; images may be missing and/or are subject to change)

The inLeague Practice Scheduler was designed with the following principles in mind:

* One or more league schedulers will designate a series of **practice slots** on one or more fields for a particular program which are made available for head coaches to self-select for their team(s)
* Typically, practice slots are **recurring** (e.g. "Turf Field 1 beginning Monday, April 7th at 4:00pm for 1 hour, every week for 8 weeks") but **individual** slots may also be added.
* Similar to a **game slot**, a practice slot is the designation of field space at a particular time on a given date. Unlike game slots, practice slots may have any number of teams assigned at the same time.
* Practice slots are designated as belonging to one or more **divisions** within a **program**, and head coaches assigned to teams in those divisions can sign up for them.
* A coach may choose only one recurring practice slot, but may be given a **permit** to request additional slots.

### Creating Practice Slots (**Game Schedulers** and **System Administrators)**

![image.png](uploads/02e0c2c202006687bda2fa2560bf4975/image.png){width=748 height=435}

Each practice slot requires the following data:

* **Season** and **Field:** the field where the practice will occur and the season pertinent to the practice schedule.
* **Division(s)**: At least one division whose head coaches will be able to sign up for the practice slot. If multiple divisions are selected, the slot(s) created are available to all coaches in all teams in those divisions.
* **Max # of Teams:** The number of teams which may practice on the field at the same time, e.g. if two teams can practice on the same field together, then coaches for two teams will be able to choose this slot. 
* **Visible On or After:** The date and time when the slot(s) are visible to head coaches to choose for their team(s).
* **# of slots, Starting at, Duration of, Initial Week:** The date and time of the first practice slot to create. If **Create (#) practice slots** is more than 1, inLeague will generate multiple slots, each with the specified duration.
* **Individual vs. Recurring Practices:** A **recurring practice** designates all the created slots as linked, such that a coach selecting one slot will receive all the linked slots as well. This is intended for weekly practices that occur on the same date and time on the same field: coaches may only choose one slot per team (unless they are given permits to choose additional slots) so the core functionality of the practice scheduler requires recurring, linked practices to be useful. **Individual practices** are meant to accommodate one-off schedule changes or special circumstances.
* **Initial Week:** The date of the first practice slot. If **Initial Week Only** is selected, the practice(s) created will only be created for that week. If **2 weeks** or more are selected, each subsequent week will get the same number of practice slots created beginning at the same times.
* **Additional Days per Week:** If the field has the same schedule for the same divisions at the same times with the same durations on another day of the week, the day(s) may be selected and inLeague will create the specified number of slots for the specified number of weeks on the additional day(s) selected.

Once slots are created and visible, coaches can access the practice scheduler to sign up their team(s).

### Coach Self-Selection Tool

![image.png](uploads/51891137b3567e306fc62f76d4eff8b9/image.png){width=675 height=570}

The coach interface is straightforward: they are shown a calendar with available slots for the team they have selected, and each available slot has a **Sign Up** button which will show them the recurring time slot they've selected and ask them to confirm their selection.

**A coach may only have one outstanding time slot selection per team per season** unless they are given permits for additional selections. They can only choose another slot if they first cancel the previously selected slot.

### Granting Permits / Rain checks

![image.png](uploads/3361d5b7acfb22dd15c968cb597620b9/image.png){width=534 height=444}

Ordinarily, once a coach has chosen a time slot for their team, they cannot choose an additional slot. When desired, coaches may be given permits to request additional slots (whether one-off, indivudal slots or recurring; whatever is available).

### Reporting

The reporting tab of the practice scheduler will show all created practice slots as well as the coach and team that have selected them.