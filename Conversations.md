From prior Martz Lab postdoc
It depends how you are operating the durafet, whether you are using a cap adapter or a UDA. I've attached a couple references for how to calibrate SeaFETs, which use the cap adapter (has a voltage output). The Bresnahan et al one has a numbered list on how to calibrate a sensor in situ.

If you are using a UDA, then you should stick the probe into a solution of known pH (either CRM, tris buffer, or of SW that you measured the pH using a spec), and then just apply an offset to the pH output of the UDA. The Durafets work best if most of the probe (plastic part) is the same temperature, so make sure to submerge the whole probe and wait a while (10-15 min) when you calibrate the sensor. That should get you the best results.
2w


----

Question:
 "We are using the Durafets (see attached) to control pH based on feedback to the sensors in header tanks, with data logging in header and in experimental tanks.
In your opinion, is it enough to calibrate with a single point calibration using Dickson Tris standards and check for drift against these standards daily or every other day throughout the duration of the experiment? I think they have only used NBS buffers to date."

Answer:
"those look like UDAs. Yep, a single point calibration is sufficient, because we have established Durafets have a Nernstian response (in other words, there's no pH dependent errors, so a single point calibration is sufficient). I can send you a reference for that, if you need to convince people. And personally, if it's just to measure header tank pH, I don't think you need to use Tris. You can get away with just measuring the pH of some SW (preferably near atmospheric pCo2 to reduce sampling errors) by spectrophotometry, if you have the capabilities of doing that. You can do that a couple of times over a couple of days, and make sure it's consistent. But do make sure that the whole probe is submerged when you do this, or else you will get unrepetable measurements, and it will seem like the durafet drifted, but it really doesn't.

In my experience, Durafets just... don't drift. When they fail, they just die and it's obvious. So checking their drift daily, or even every couple of days is completely unnecessary. If you want, you can check it weekly, just to be sure. I would strongly recommend not using NBS buffers, once durafets are making measurements in SW. The two solutions have very different ionic strengths, so it could take hours to restabilize in the new solution. So you would probably think it drifted and "recalibrate" the sensor, when in fact it didn't. The best way would be to, again, just measure the pH of the header tank via spec, and just don't touch the durafet."
1w

---

Another follow up with Yui... Tris is fine if we don't have a spec on site.