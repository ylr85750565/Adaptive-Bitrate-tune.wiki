Welcome to the Adaptive-Bitrate-tune wiki!


 ### inter-arrival 

timestamp is an unsigned 32-bit integer, the way to check if the timestamp is in order:

    inline bool IsNewerTimestamp(uint32_t timestamp, uint32_t prev_timestamp) {
	return timestamp != prev_timestamp &&
		static_cast<uint32_t>(timestamp - prev_timestamp) < 0x80000000;
    }