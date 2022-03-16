## General
`{has_image}content{/has_image}`
event has a featured image.

`{is_recurrence}content{/is_recurrence}`
event is part of a recurring set

`{is_private}content{/is_private}`
event is marked as private

`{has_time}content{/has_time}`
event is not an all-day event and does not have the same start/end times.

`{all_day}content{/all_day}`
event is an all-day event (regardless of start/end times).

{is_past}content{/is_past}

event is in the past

{is_future}content{/is_future}

event is in the future

{is_current}content{/is_current}

event is currently happening (according to timezone of your WordPress site)

Bookings
{has_bookings}content{/has_bookings}

event has bookings enabled (regardless of space availability)

{no_bookings}content{/no_bookings}

event does not have bookings enabled (will not show for events with bookings enabled but not available for booking, e.g. if fully booked or bookings are closed)

{fully_booked}content{/fully_booked}

event has bookings enabled and spaces are not available. This does not take into account whether the user currently viewing the event can book any of those spaces (for example, there are member only tickets and a guest is viewing).

{has_spaces}content{/has_spaces}

event has bookings enabled and spaces are available. This does not take into account whether the user currently viewing the event can book any of those spaces (for example, there are member only tickets and a guest is viewing).

{bookings_open}content{/bookings_open}

event has bookings enabled and spaces are available for the current user viewing the page

{bookings_closed}content{/bookings_closed}

event has bookings enabled and spaces are not available for the current user viewing the page

{is_free}content{/is_free}

event is free, meaning there is no ticket with a price greater than 0

{not_free}content{/not_free}

event is not free, meaning there is a ticket with a price greater than 0

{is_free_now}content{/is_free_now}

event is free at the time of viewing, meaning there is no available ticket with a price greater than 0 at that specific time

{not_free_now}content{/not_free_now}

event is not free at the time of viewing, meaning there is an available ticket with a price greater than 0 at that specific time

{is_user_attendee}content{/is_user_attendee}

logged in user has a booking for the event. The booking can be of any status, if you’d like to restrict content to users with a booking of a specific status, you can add the status to the conditional placeholder with the status number (for example, pending is 0, confirmed is 1) like so: {is_user_attendee_1}content{/is_user_attendee_1}.

{not_user_attendee}content{/not_user_attendee}

logged in user does not have a booking for the event. The booking can be of any status, if you’d like to restrict content to users without a booking of a specific status, you can add the status to the conditional placeholder with the status number (for example, pending is 0, confirmed is 1) like so: {not_user_attendee_1}content{/not_user_attendee_1}.