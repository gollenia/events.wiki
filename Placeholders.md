## Switches
`{has_bookings}content{/has_bookings}` Content is shown when event has booking enabled
'no_bookings' => (!$this->event_rsvp && get_option('dbem_rsvp_enabled')),
					'no_location' => !$this->has_event_location() && !$this->has_location(),
					'has_location' => ( $this->has_location() && $this->get_location()->location_status ) || $this->has_event_location(),
					'has_event_location' => $this->has_event_location(),
					'has_image' => $this->get_image_url() != '',
					'has_time' => ( $this->event_start_time != $this->event_end_time && !$this->event_all_day ),
					'all_day' => ($condition == 'all_day'),
					'has_spaces' => $this->event_rsvp && $this->get_bookings()->get_available_spaces() > 0,
					'fully_booked' => $this->event_rsvp && $this->get_bookings()->get_available_spaces() <= 0,
					'is_free' => !$this->event_rsvp || $this->is_free( $condition == 'is_free_now' ),
					'is_recurrence' => $this->is_recurrence(),
					'is_private' => $this->event_private == 1,