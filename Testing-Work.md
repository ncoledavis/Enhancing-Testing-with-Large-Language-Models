# Enhancing Testing with Large Language Models: My Work

**Product:** North Vacation Booking

**Note about the AI:** The LLM I used was Kiro (an AI assistant). The responses in Step 2 and Step 3 were written by it. I checked them in Steps 4 to 7. 

---

## Price formula (I figured this out first so I can check the math)

```
total = (nights x $200) + $50 cleaning fee + (guests over 5 x $25 x nights)
```

Guests over 5 = guests - 5, but never less than 0.

---

## Step 1: My Own Test Ideas

| # | Requirement | Input or Action | Expected Result |
| - | ----------- | --------------- | --------------- |
| 1 | Nights between 1 and 31 (lowest valid) | Check-in Jun 1, checkout Jun 2, 2 guests | Booking is accepted. 1 night. Total $250 |
| 2 | Nights between 1 and 31 (highest valid) | Check-in Jun 1, checkout Jul 2 (31 nights), 2 guests | Booking is accepted. Total $6,250 |
| 3 | Nights between 1 and 31 (too many) | Check-in Jun 1, checkout Jul 3 (32 nights), 2 guests | Error for invalid booking info. No booking made |
| 4 | Check-in must be before checkout | Check-in Jun 5, checkout Jun 5 (0 nights) | Error for invalid booking info |
| 5 | Check-in must be before checkout | Check-in Jun 5, checkout Jun 3 | Error for invalid booking info |
| 6 | Guests between 1 and 12 (too many) | 13 guests, 3 nights | Error for invalid booking info |
| 7 | Guests between 1 and 12 (too few) | 0 guests, 3 nights | Error for invalid booking info |
| 8 | Extra guest fee (5 guests is the edge) | 5 guests, 5 nights | $1,000 + $50 = $1,050. No extra guest fee |
| 9 | Extra guest fee (6 guests) | 6 guests, 4 nights | $800 + $50 + (1 x $25 x 4 = $100) = $950 |
| 10 | Unavailable dates produce an unavailable error | Book dates that are already booked | "Unavailable" error |
| 11 | Checkout date is not a reserved night | Existing booking Jun 1 to Jun 4. New booking Jun 4 to Jun 6 | Accepted, because Jun 4 is only a checkout day for the first booking |
| 12 | All requested nights must be available | Existing booking Jun 3 to Jun 4. New booking Jun 1 to Jun 6 | "Unavailable" error, because Jun 3 is taken |

---

## Step 2: General Prompt

**Prompt used:**

```text
Create tests for a vacation booking application.
```

### Complete response (saved)

> Here are some tests for a vacation booking application.
>
> **Search and Browse**
> 1. Search for vacation rentals by destination and verify results are shown.
> 2. Filter results by price, rating, and amenities.
> 3. Sort results by price low to high.
> 4. Verify the map view shows the right locations.
>
> **Booking**
> 5. Book a property with valid dates and verify a confirmation is shown.
> 6. Try to book with the check-in date after the checkout date and verify an error appears.
> 7. Try to book dates that are already taken and verify an error appears.
> 8. Verify that the total price is calculated correctly.
> 9. Book a property with the maximum number of guests.
> 10. Leave required fields empty and verify error messages appear.
>
> **Payments**
> 11. Pay with a valid credit card and verify the payment goes through.
> 12. Pay with an expired credit card and verify it is declined.
> 13. Verify a refund is issued when a booking is cancelled.
>
> **User Accounts**
> 14. Register a new user and log in.
> 15. Log in with the wrong password and verify an error appears.
> 16. Reset a password with the "forgot password" link.
>
> **Non-functional**
> 17. Verify the site loads in under 3 seconds.
> 18. Verify the site works in Chrome, Firefox, and Safari.
> 19. Test the site on mobile devices.
> 20. Verify the site is protected against SQL injection.
> 21. Verify that emails are sent after a booking.

### Evaluation of the general response

| AI-Generated Idea | Useful, Vague, Unsupported, or Incorrect | Explanation |
| ----------------- | ---------------------------------------- | ----------- |
| 1. Search by destination | Unsupported | The requirements say nothing about searching. |
| 2. Filter by price, rating, amenities | Unsupported | No filters in the requirements. |
| 3. Sort by price | Unsupported | No sorting in the requirements. |
| 4. Map view | Unsupported | No map in the requirements. |
| 5. Book with valid dates, see confirmation | Vague | It is a good idea, but it gives no dates, guests, or price. "Confirmation" is not described in the requirements either. |
| 6. Check-in after checkout gives an error | Useful | Matches the requirement. It could be more exact, like which dates, and it misses the case where the dates are equal. |
| 7. Already taken dates give an error | Useful | Matches the unavailable requirement, but it should say the error is an "unavailable" error. |
| 8. Total price is correct | Vague | Which total? It has no numbers, so I can't tell if the answer is right. |
| 9. Maximum guests | Vague | It does not say the max is 12 or what the price should be. |
| 10. Empty required fields | Vague | Matches "invalid booking information produces an error" a little, but it does not say which fields. |
| 11. Valid credit card | Unsupported | No payments in the requirements. |
| 12. Expired credit card | Unsupported | Same reason. |
| 13. Refund on cancel | Unsupported | No cancel or refund rules. |
| 14. Register and log in | Unsupported | No accounts in the requirements. |
| 15. Wrong password | Unsupported | Same reason. |
| 16. Password reset | Unsupported | Same reason. |
| 17. Loads in under 3 seconds | Unsupported | No performance requirement. The 3 seconds was made up. |
| 18. Browsers | Unsupported | No browser list was given. |
| 19. Mobile | Unsupported | Not in the requirements. |
| 20. SQL injection | Unsupported | Not in the requirements. It is still a good general idea, but I can't treat it as a requirement. |
| 21. Emails after booking | Unsupported | No emails in the requirements. |

**Useful:** 6 and 7.

**Too vague:** 5, 8, 9, 10.

**Not supported by the requirements:** 1 to 4, 11 to 21. This is most of the list. The AI hallucinated features because it did not know what the app does.

**Important requirements it missed:**
- 1 to 31 night limit (and its boundaries)
- 1 to 12 guest limit (and its boundaries)
- $200 per night
- $50 cleaning fee
- $25 extra per guest over 5, per night
- Checkout date is not counted as a night
- All nights must be available (partial overlap)

**Unclear or incomplete expected results:** "verify it works", "verify an error appears", and "verify the total is correct" are used with no numbers or error names.

---

## Step 3: Contextual Prompt

### Prompt used

```text
You are a software tester helping me design test cases for a web app called North Vacation Booking. I am the tester and I will make the final decisions about which tests to use, so you are only giving me ideas to review.

Task: Design 15 test ideas for the booking feature using the requirements below. Use boundary value analysis, equivalence partitioning, and decision-table style thinking for the price rules. Think about these risks: off-by-one mistakes with nights, math mistakes in the price, the checkout date being counted by mistake, and partial overlaps with existing bookings.

Requirements:
- A reservation must be between 1 and 31 nights.
- A reservation must include between 1 and 12 guests.
- The price is $200 per night.
- Each valid reservation includes a one-time $50 cleaning fee.
- Each guest over five costs an additional $25 per night.
- The check-in date must occur before the checkout date.
- The checkout date is not counted as a reserved night.
- All requested nights must be available.
- Invalid booking information produces an error.
- Unavailable dates produce an unavailable error.

Rules:
- Do NOT invent requirements. Do not add things like payments, accounts, search, cancellations, or performance limits.
- If something is not in the requirements (for example, past dates or date format), do not guess. List it at the end as an "Open Question".
- Show the math for every price.

For each test idea, give me:
1. ID
2. Requirement being tested
3. Technique used
4. Preconditions
5. Input (check-in, checkout, guests)
6. Expected result (exact price or exact error type)
```

### Complete response (saved)

> Here are 15 test ideas. You should review them before using them.
>
> **CT-01**
> - Requirement: 1 to 31 nights (lowest valid)
> - Technique: Boundary value
> - Preconditions: Dates are open
> - Input: Check-in Jun 1, checkout Jun 2, 1 guest
> - Expected: Accepted. 1 night. $200 + $50 = **$250**
>
> **CT-02**
> - Requirement: 1 to 31 nights (highest valid)
> - Technique: Boundary value
> - Preconditions: Dates are open
> - Input: Check-in Jun 1, checkout Jul 2, 1 guest
> - Expected: Accepted. 31 nights. (31 x $200) + $50 = $6,200 + $50 = **$6,250**
>
> **CT-03**
> - Requirement: 1 to 31 nights (just over)
> - Technique: Boundary value
> - Preconditions: Dates are open
> - Input: Check-in Jun 1, checkout Jul 3, 1 guest
> - Expected: Error (invalid booking information). 32 nights
>
> **CT-04**
> - Requirement: Check-in before checkout (zero nights)
> - Technique: Boundary value
> - Preconditions: None
> - Input: Check-in Jun 5, checkout Jun 5, 2 guests
> - Expected: Error (invalid booking information)
>
> **CT-05**
> - Requirement: Check-in before checkout (reversed)
> - Technique: Equivalence partitioning
> - Preconditions: None
> - Input: Check-in Jun 10, checkout Jun 5, 2 guests
> - Expected: Error (invalid booking information)
>
> **CT-06**
> - Requirement: 1 to 12 guests (lowest valid)
> - Technique: Boundary value
> - Preconditions: Dates are open
> - Input: Jun 1 to Jun 4, 1 guest
> - Expected: Accepted. (3 x $200) + $50 = **$650**
>
> **CT-07**
> - Requirement: 1 to 12 guests (zero)
> - Technique: Boundary value
> - Preconditions: None
> - Input: Jun 1 to Jun 4, 0 guests
> - Expected: Error (invalid booking information)
>
> **CT-08**
> - Requirement: 1 to 12 guests (highest valid) and extra guest fee
> - Technique: Boundary value
> - Preconditions: Dates are open
> - Input: Jun 1 to Jun 3 (2 nights), 12 guests
> - Expected: Accepted. (2 x $200) + $50 + (7 x $25 x 2) = $400 + $50 + $350 = **$800**
>
> **CT-09**
> - Requirement: 1 to 12 guests (just over)
> - Technique: Boundary value
> - Preconditions: None
> - Input: Jun 1 to Jun 3, 13 guests
> - Expected: Error (invalid booking information)
>
> **CT-10**
> - Requirement: Extra guest fee starts after 5 guests
> - Technique: Boundary value
> - Preconditions: Dates are open
> - Input: Jun 1 to Jun 4 (3 nights), 5 guests
> - Expected: Accepted. (3 x $200) + $50 = **$650**. No extra guest fee
>
> **CT-11**
> - Requirement: Extra guest fee starts after 5 guests
> - Technique: Boundary value
> - Preconditions: Dates are open
> - Input: Jun 1 to Jun 4 (3 nights), 6 guests
> - Expected: Accepted. (3 x $200) + $50 + (1 x $25 x 3) = $600 + $50 + $75 = **$725**
>
> **CT-12**
> - Requirement: Cleaning fee is one time, not per night
> - Technique: Decision table
> - Preconditions: Dates are open
> - Input: Jun 1 to Jun 8 (7 nights), 4 guests
> - Expected: Accepted. (7 x $200) + $50 = **$1,450**
>
> **CT-13**
> - Requirement: Checkout date is not a reserved night
> - Technique: Scenario
> - Preconditions: Existing booking Jun 1 to Jun 4
> - Input: New booking Jun 4 to Jun 6, 2 guests
> - Expected: Accepted. (2 x $200) + $50 = **$450**
>
> **CT-14**
> - Requirement: All nights must be available (partial overlap)
> - Technique: Scenario
> - Preconditions: Existing booking Jun 3 to Jun 5
> - Input: New booking Jun 1 to Jun 4, 2 guests
> - Expected: Unavailable error, because the night of Jun 3 is taken
>
> **CT-15**
> - Requirement: Unavailable dates produce an unavailable error
> - Technique: Equivalence partitioning
> - Preconditions: Existing booking Jun 10 to Jun 15
> - Input: Same dates, Jun 10 to Jun 15, 2 guests
> - Expected: Unavailable error
>
> **Open Questions (not in requirements, so I did not invent answers):**
> - Are past dates allowed?
> - What date format does the app accept?
> - What exact text does the error show?
> - Is a non-whole number of guests (like 2.5) rejected?
> - If a booking is both invalid and unavailable, which error shows first?

---

## Step 4: Evaluate the Contextual Response

I checked every price myself with the formula at the top.

| AI-Generated Idea | Accept, Revise, or Reject | Reason | Required Correction |
| ----------------- | ------------------------- | ------ | ------------------- |
| CT-01 | Accept | Jun 1 to Jun 2 is 1 night. $200 + $50 = $250. Right. | None |
| CT-02 | Accept | Jun 1 to Jul 2 is 30 days in June (Jun 1 to Jul 1) plus 1 more = 31 nights. $6,200 + $50 = $6,250. Right. | None |
| CT-03 | Accept | Jun 1 to Jul 3 is 32 nights. Just over the limit. | Say which error to expect (invalid booking information, not unavailable) |
| CT-04 | Accept | 0 nights breaks the "check-in before checkout" rule. | None |
| CT-05 | Accept | Reversed dates. Good equivalence class. | None |
| CT-06 | Accept | 3 nights x $200 = $600 + $50 = $650. Right. | None |
| CT-07 | Accept | 0 is just below the lowest valid guest count. | None |
| CT-08 | Accept | 2 nights, 12 guests: $400 + $50 + 7 x $25 x 2 ($350) = $800. Right. | None |
| CT-09 | Accept | 13 is just over the max. | None |
| CT-10 | Accept | 5 guests has no extra fee. $650. Right. | None |
| CT-11 | Accept | 6 guests: 1 extra guest x $25 x 3 nights = $75. $600 + $50 + $75 = $725. Right. | None |
| CT-12 | Revise | The math is right ($1,400 + $50 = $1,450). A 1 night test can't tell if the cleaning fee is "per booking" or "per night", and this one can, which is good. But it would be stronger if it also had extra guests. | Add a second version: 7 nights, 8 guests = $1,400 + $50 + (3 x $25 x 7 = $525) = $1,975. This checks that the extra guest fee is per night and the cleaning fee is not. |
| CT-13 | Accept | Good test of "checkout is not a night". Price: 2 x $200 + $50 = $450. Right. | None. I need a precondition that the first booking really exists in the app. |
| CT-14 | Revise | Existing booking is Jun 3 to Jun 5 (nights Jun 3 and 4). New booking Jun 1 to Jun 4 (nights Jun 1, 2, 3). Jun 3 overlaps, so the error is right. But the AI's reason is fine only because Jun 3 is a night in both. | Spell out the night lists in the test so another tester doesn't get confused. |
| CT-15 | Accept | Exact same dates is the simplest overlap. | None |
| Open Questions | Accept | The AI did not guess. These are real gaps in the requirements. | I should ask the person who wrote the requirements. |

### Checks

- **Inputs follow the requirements:** Yes. Every input is within the rules, or it is just outside them on purpose.
- **Expected results specific:** Mostly. Prices are exact. The error tests say "error" but there is no exact message, because the requirements don't give one.
- **Pricing correct:** All 9 price calculations were right.
- **Boundaries correct:** 1 and 31 nights, 0 and 13 guests, 1 and 12 guests, and 5 and 6 guests. All correct.
- **Can they be performed:** Yes, but the tests with existing bookings need setup first. The test data for the "existing booking" has to be created.
- **Unsupported assumptions:** I did not find any in the tests. The prompt told it not to invent things, and it listed the unknowns.
- **Missing requirements:**
  - The test for 12 guests with 1 night is missing.
  - There is no test where a booking is just before an existing booking (check-out equals the existing check-in). CT-13 only does the "after" side.
  - There is no test for a booking that completely contains an existing one.
  - There is no test for the biggest price: 31 nights with 12 guests = $6,200 + $50 + (7 x $25 x 31 = $5,425) = $11,675.

---

## Step 5: Compare the Prompts

**Which prompt was more useful?** The contextual prompt. Almost all 15 ideas could be used. Only 2 of 21 from the general prompt were really useful.

**How adding requirements changed the response:** The general answer was about a made-up app with search, payments, and logins. With the requirements, the AI stayed on the booking rules. It also gave exact prices and boundary values, and it told me what it didn't know instead of guessing.

**One weakness in the general response:** It made up features (search, payments, accounts, emails, a 3 second limit) that aren't in the requirements.

**One weakness that remained in the contextual response:** The error tests say "error" but don't give exact error messages. It also needs setup data for existing bookings that it did not describe in detail.

**One test idea the LLM suggested that I didn't think of:** CT-12, a longer stay that checks the cleaning fee is charged one time. Also CT-08, checking the highest guest count with the extra fee together. I only tested 5 and 6 guests.

**One test idea I made that the LLM missed:** My idea #12, a long new booking that covers an existing booking in the middle (Jun 1 to Jun 6 over Jun 3 to Jun 4). The AI only did partial overlap and exact overlap.

---

## Step 6: Final Test Cases

Prices were all checked by hand.

| Test Case ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Source |
| ------------ | ----------- | ------------- | ----------------- | --------------- | ------ |
| TC-01 | 1 to 31 nights (lowest) and price | Jun 1 and Jun 2 are open | Check-in Jun 1, checkout Jun 2, 1 guest | Accepted. $200 + $50 = $250 | AI-generated and verified (CT-01) |
| TC-02 | 1 to 31 nights (highest) | Jun 1 to Jul 2 are open | Check-in Jun 1, checkout Jul 2, 1 guest | Accepted. 31 nights. $6,200 + $50 = $6,250 | AI-generated and verified (CT-02) |
| TC-03 | 1 to 31 nights (over the limit) | None | Check-in Jun 1, checkout Jul 3, 1 guest | Invalid booking error. No reservation is created | AI-generated and revised (error type added) |
| TC-04 | Check-in before checkout | None | Check-in Jun 5, checkout Jun 5, 2 guests | Invalid booking error | Human-generated |
| TC-05 | Check-in before checkout | None | Check-in Jun 5, checkout Jun 3, 2 guests | Invalid booking error | Human-generated |
| TC-06 | 1 to 12 guests (over the limit) | Dates are open | Jun 1 to Jun 4, 13 guests | Invalid booking error | Human-generated |
| TC-07 | 1 to 12 guests (under the limit) | Dates are open | Jun 1 to Jun 4, 0 guests | Invalid booking error | AI-generated and verified (CT-07) |
| TC-08 | Extra guest fee (5 guests, no fee) | Dates are open | Jun 1 to Jun 6 (5 nights), 5 guests | Accepted. $1,000 + $50 = $1,050 | Human-generated |
| TC-09 | Extra guest fee (6 guests) | Dates are open | Jun 1 to Jun 4 (3 nights), 6 guests | Accepted. $600 + $50 + (1 x $25 x 3 = $75) = $725 | AI-generated and verified (CT-11) |
| TC-10 | Extra guest fee is per night, cleaning fee is one time | Dates are open | Jun 1 to Jun 8 (7 nights), 8 guests | Accepted. $1,400 + $50 + (3 x $25 x 7 = $525) = $1,975 | AI-generated and revised (CT-12 with extra guests added) |
| TC-11 | Max guests with extra fee | Dates are open | Jun 1 to Jun 3 (2 nights), 12 guests | Accepted. $400 + $50 + (7 x $25 x 2 = $350) = $800 | AI-generated and verified (CT-08) |
| TC-12 | Checkout date is not a reserved night | Existing booking Jun 1 to Jun 4 | New booking Jun 4 to Jun 6, 2 guests | Accepted. $400 + $50 = $450 | AI-generated and verified (CT-13) |
| TC-13 | All nights must be available (partial overlap) | Existing booking Jun 3 to Jun 5 (nights Jun 3, Jun 4) | New booking Jun 1 to Jun 4 (nights Jun 1, 2, 3), 2 guests | Unavailable error. No reservation is created | AI-generated and revised (nights listed out) |
| TC-14 | All nights must be available (new booking covers an old one) | Existing booking Jun 3 to Jun 4 (night Jun 3) | New booking Jun 1 to Jun 6, 2 guests | Unavailable error. No reservation is created | Human-generated |
| TC-15 | Unavailable dates produce unavailable error | Existing booking Jun 10 to Jun 15 | Same dates, Jun 10 to Jun 15, 2 guests | Unavailable error (not the invalid booking error) | AI-generated and verified (CT-15) |

**Still unknown (needs an answer from the requirement owner):** past dates, date format, exact error text, and which error shows when a booking is both invalid and unavailable.

---

## Step 7: Reflection

**1. What did the LLM help you complete more quickly?**
It wrote out a lot of test ideas fast, with the steps and a place for the math. It also found CT-12 and the 12 guest boundary combined with the fee, which I hadn't thought of. It also made a list of questions I should ask.

**2. What information did the LLM misunderstand, overlook, or invent?**
With the general prompt it invented almost everything: search, filters, payments, accounts, emails, a 3 second load time, and browser support. It also missed all the pricing rules. With the contextual prompt it invented nothing that I found, but it did not cover a booking that surrounds an existing one, and its error expected results had no exact text.

**3. What knowledge did you need to evaluate its response?**
I needed to know the requirements well, how to do boundary value analysis, and how to count nights (the checkout day doesn't count). I also needed to do the price math myself, and I needed to know which date counts were right, like Jun 1 to Jul 2 being 31 nights.

**4. What could happen if a tester used the response without reviewing it?**
They would write tests for features that don't exist, like payments and logins, and waste time. They could also accept a wrong price and then "pass" a bug, or miss bugs because important cases (like the overlap one) were never tested. The team would think the app is tested when it isn't.

**5. Which testing decisions should remain the responsibility of the tester?**
- Deciding which tests are worth running
- Checking that the expected results are right
- Deciding what is in scope and what isn't
- Asking about unclear requirements instead of guessing
- Deciding if a test passed or failed
- Deciding if the testing is enough to release

---

