### Contact Form
This Theme Include a Basic Contact Form With Jquery Validation. Having Input Fields Name, Email, Mobile Number, Subject and Message.


Contact Form Code
<form action="" method="post" role="form" class="contactForm">
	<div class="form-group">
		<input type="text" name="name" class="form-control input-text" id="name" placeholder="Your Name" data-rule="minlen:2"
                                    data-msg="Please enter at least 2 chars" />
		<div class="validation"></div>
	</div>
	<div class="form-group">
		<input type="email" class="form-control input-text" name="email" id="email"
                                    placeholder="Your Email" data-rule="email" data-msg="Please enter a valid email" />
		<div class="validation"></div>
	</div>
	<div class="form-group">
		<input type="number" class="form-control input-text" name="Mobile" id="Mobile"
                                    placeholder="Your Mobile Number" data-rule="minlen:10"
                                    data-msg="Please enter a valid Mobile Number" />
		<div class="validation"></div>
	</div>
	<div class="form-group">
		<input type="text" class="form-control input-text" name="subject" id="subject"
                                    placeholder="Subject" data-rule="minlen:5"
                                    data-msg="Please enter at least 5 chars of subject" />
		<div class="validation"></div>
	</div>
	<div class="form-group">
		<textarea class="form-control input-text text-area" name="message" rows="5"
                                    data-rule="required" data-msg="Please write something for us"
                                    placeholder="Message"></textarea>
		<div class="validation"></div>
	</div>
	<div class="text-center">
		<button type="submit" class="input-btn">Send Message</button>
	</div>
</form>