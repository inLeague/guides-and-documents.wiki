(This guide is under construction during the Spring of 2025 while the practice scheduler is being developed; images may be missing and/or are subject to change)

The inLeague Practice Scheduler was designed with the following principles in mind:

* One or more league schedulers will designate a series of **practice slots** on one or more fields for a particular program which are made available for head coaches to self-select for their team(s)
* Typically, practice slots are **recurring** (e.g. "Turf Field 1 beginning Monday, April 7th at 4:00pm for 1 hour, every week for 8 weeks") but **individual** slots may also be added.
* Similar to a **game slot**, a practice slot is the designation of field space at a particular time on a given date. Unlike game slots, practice slots may have any number of teams assigned at the same time.
* Practice slots are designated as belonging to one or more **divisions** within a **program**, and head coaches assigned to teams in those divisions can sign up for them.
* A coach may choose only one recurring practice slot, but may be given a **permit** to request additional slots.

### Creating Practice Slots (**Game Schedulers** and **System Administrators)**

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/5afd311c36d86a7e431f543ac90f90dd/image.png" alt="image.png" width="1043" height="640">

Each practice slot requires the following data:

* **Season** and **Field:** the field where the practice will occur and the season pertinent to the practice schedule.
* **Division(s)**: At least one division whose head coaches will be able to sign up for the practice slot. If multiple divisions are selected, the slot(s) created are available to all coaches in all teams in those divisions.
* **Max # of Teams:** The number of teams which may practice on the field at the same time, e.g. if two teams can practice on the same field together, then coaches for two teams will be able to choose this slot. **For overlapping slots, the smallest value is used** (see below)
* **Visible On or After:** The date and time when the slot(s) are visible to head coaches to choose for their team(s).
* **# of slots, Starting at, Duration of, Initial Week:** The date and time of the first practice slot to create. If **Create (#) practice slots** is more than 1, inLeague will generate multiple slots, each with the specified duration.
* **Individual vs. Recurring Practices:** A **recurring practice** designates all the created slots as linked, such that a coach selecting one slot will receive all the linked slots as well. This is intended for weekly practices that occur on the same date and time on the same field: coaches may only choose one slot per team (unless they are given permits to choose additional slots) so the core functionality of the practice scheduler requires recurring, linked practices to be useful. **Individual practices** are meant to accommodate one-off schedule changes or special circumstances.
* **Initial Week:** The date of the first practice slot. If **Initial Week Only** is selected, the practice(s) created will only be created for that week. If **2 weeks** or more are selected, each subsequent week will get the same number of practice slots created beginning at the same times.
* **Additional Days per Week:** If the field has the same schedule for the same divisions at the same times with the same durations on another day of the week, the day(s) may be selected and inLeague will create the specified number of slots for the specified number of weeks on the additional day(s) selected.

Once slots are created and visible, coaches can access the practice scheduler to sign up their team(s).

#### Overlapping Slots, or Start Time Options - Max Teams per Slot

Given a field available from 4:00pm to 7:30pm, it may be desirable to allow coaches to select slots that start on the hour or on the half hour. To accommodate this scenario, the practice scheduler supports the creation of overlapping (or conflicting) slots in which the selection of one slot (e.g. 4:30-5:30pm) will preclude the selection of overlapping slots (4:00-5:00pm or 5:00pm-6:00pm).

To supply coaches with a choice of slots, create both 'tracks' (e.g. 4:00-5:00, 5:00-6:00, 6:00-7:00pm slots; and then 4:30-5:30, 5:30-6:30, and 6:30-7:39pm slots).  As soon as a coach selects any of the above slots, the relevant overlapping slots will become unavailable.

In instances where multiple teams can practice on a field at the same time, the scheduler will use the **lowest value** of **max teams per slot** within an overlapping time window. For example, if the 4:00-5:00pm slot and the 4:30-5:30pm slot both allow two teams, then one coach may select the 4:00pm slot while another selects the 4:30pm slot (or both may select the 4:00pm slot); but if the 4:30-5:30pm slot allows only one team, then any team signing up at either 4:00pm or 4:30pm will render that slot unavailable to other teams.

### Coach Self-Selection Tool

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/51891137b3567e306fc62f76d4eff8b9/image.png" alt="image.png" width="675" height="570">

The coach interface is straightforward: they are shown a calendar with available slots for the team they have selected, and each available slot has a **Sign Up** button which will show them the recurring time slot they've selected and ask them to confirm their selection.

**A coach may only have one outstanding time slot selection per team per season** unless they are given permits for additional selections. They can only choose another slot if they first cancel the previously selected slot.

### Granting Permits / Rain checks

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/3361d5b7acfb22dd15c968cb597620b9/image.png" alt="image.png" width="534" height="444">

Ordinarily, once a coach has chosen a time slot for their team, they cannot choose an additional slot. When desired, coaches may be given permits to request additional slots (whether one-off, indivudal slots or recurring; whatever is available).

### Schedule Cloning

<img width="1488" height="532" alt="image" src="https://github.com/user-attachments/assets/fe19b82d-3460-411b-b72b-59e1c31308a6" />

If you repeat practice schedules between Fall and Spring (or any two seasons) such that you do not need coaches to self-select new practice slots, you may clone an existing practice schedule for one or more divisions or even an entire program. Doing so will assign the same teams to the same days of the week and times, but the schedule will affect the coaches and players assigned to those teams in the target season.

### Reporting

The reporting tab of the practice scheduler will show all created practice slots as well as the coach and team that have selected them.