Use calendar view to get the occurrences, exceptions, and single instances of events in a specified time range from the user's primary calendar or from a different calendar.

If you want to get calendar view for the default calendar use:

```
java.util.Calendar dateStart;
java.util.Calendar dateEnd;

...

List<Event> calendarView = client.getMe().getCalendarView()
                            .addParameter("startdatetime",dateStart)
                            .addParameter("enddatetime", dateEnd)
                            .read().get();
```

Otherwise, for a particular calendar, use:

```
java.util.Calendar dateStart;
java.util.Calendar dateEnd;
String calendarId;
...

List<Event> calendarViewForCalendar = client.getMe().getCalendar(calendarId)
                            .getCalendarView()
                            .addParameter("startdatetime", dateStart)
                            .addParameter("enddatetime", dateEnd)
                            .read().get();

```

For more information, see the [integration tests](https://github.com/OfficeDev/Office-365-SDK-for-Android/blob/master/tests/e2e-test-app/app/src/main/java/com/microsoft/office365/test/integration/tests/ExchangeTests.java) or the [REST Api Documentation](http://msdn.microsoft.com/en-us/office/office365/api/calendar-rest-operations#GetCalendarView)