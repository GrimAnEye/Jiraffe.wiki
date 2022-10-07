Jiraffe uses **custom date and time fields** in tasks to distribute them across the calendar.

If there are no fields, then you need to add them to projects that you plan to manage through Jiraffe.

The pictures show the cloud version of Jira, but similar actions are carried out with the server version.

1. Go to Jira, Settings, Projects:

![jira settings - projects](images/jira1_en.jpg)

2. Find the required project, project settings:

![jira settings - project settings](images/jira2_en.jpg)

3. Go to the "Fields" menu:

![project settings - fields](images/jira3_en.jpg)

4.Edit those schemes of projects, the tasks of which will be tracked by Giraffe. If there are several of them, edit all the required ones:

![project settings - scheme](images/jira4_en.jpg)

5. Go to **custom fields**:

![scheme - custom fields](images/jira5_en.jpg)

6. Create a new field:

![fields - new field](images/jira6_en.jpg)

7. I choose type - **Date and time picker**:

![new field - type selection](images/jira7_en.jpg)

8. I give a description. Any, for setting it is not important:

![new field - description](images/jira8_en.jpg)

9. Make associations with the required screens. In my case, I display it everywhere, but in fact, it may not be appropriate everywhere:

![new field - associations](images/jira9_en.jpg)

10. As a result, the field appears in the general list. You need to find out its **ID** for use in the Giraffe. Click on the created field:

![custom field - show](images/jira10_en.jpg)

11. I go to the **Screens** tab and **hover over** the _Add or remove associated screens_ link. The browser will display **customfield_XXXXX** on the status bar, which is the field ID:

![custom field](images/jira11_en.jpg)

As a result:
1. Jira now has a field that will be tracked by the Giraffe and known by its ID, for settings.