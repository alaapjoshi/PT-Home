# Claims to confirm

- The original README said patients get almost no feedback after leaving the clinic. That claim needs evidence about at-home physical therapy experiences.
- The original README implied that hysteresis prevents sensor jitter from double-counting reps. The code shows separate thresholds, and confirming resistance to jitter would require sensor recordings or tests.
- The original README described the recording cap as about 10 minutes. The code caps the buffer at 12,000 samples. Ten minutes assumes uninterrupted recording at 20 samples per second.
- The original README stated that Safari and Firefox do not support Web Bluetooth. The app checks whether Web Bluetooth is available at runtime. A browser-wide support claim needs a current compatibility check.
- The original README listed the author's Rutgers affiliation and fields of study. The repository identifies the author, and the affiliation and fields of study need independent confirmation.
