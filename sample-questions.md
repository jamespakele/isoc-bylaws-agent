# Sample Questions for ISOC Hawaii Bylaws Bot Testing

This document contains test questions to validate the AI bot's knowledge and accuracy when answering queries about the ISOC Hawaii Chapter bylaws.

## Basic Organization Questions

### Q1: What is the full name of the organization?
**Expected Answer**: Internet Society Hawaii Chapter (ISOC Hawaii Chapter)

### Q2: What type of organization is ISOC Hawaii?
**Expected Answer**: Hawaii nonprofit corporation, 501(c)(3) tax-exempt

### Q3: What is the main purpose of ISOC Hawaii?
**Expected Answer**: To advance and promote the General Purpose and Guiding Principles of the Internet Society through local Hawaii presence, including digital skills education, cyber safety, community broadband support, and engaging rural communities.

## Membership Questions

### Q4: What are the different classes of membership?
**Expected Answer**: 
1. Voting Members: Internet Society members in Hawaii geographic region
2. Non-Voting Members: Internet Society members outside Hawaii geographic region

### Q5: Who can become a member of ISOC Hawaii?
**Expected Answer**: All individuals must first be members of the Internet Society. Voting members must be in Hawaii's geographic region, while non-voting members are outside Hawaii but still Internet Society members.

### Q6: What does "good standing" mean for members?
**Expected Answer**: Members who adhere to membership criteria, appropriate standards of conduct, and meet qualifications as determined by the Board. Members not in good standing lose membership benefits and voting rights.

### Q7: How can a member resign?
**Expected Answer**: A member may resign at any time by giving written notice to the Secretary. Resignation doesn't release obligations incurred prior to resignation.

### Q8: How can a member be expelled?
**Expected Answer**: Members can be expelled through a fair and reasonable procedure with: (1) 15+ days written notice stating reasons, and (2) opportunity to be heard orally or in writing at least 5 days before effective date.

## Officers and Leadership

### Q9: What officers does ISOC Hawaii have?
**Expected Answer**: President, Vice-President (optional), Treasurer, Secretary, and other officers as determined by the Board of Directors.

### Q10: How long do officers serve?
**Expected Answer**: Officers serve 3-year terms and may hold office for successive terms.

### Q11: What are the President's main duties?
**Expected Answer**: Presides at all Board and Member meetings, has general charge and supervision of the organization, ensures compliance with state and federal mandates, and performs duties required by the Board.

### Q12: What are the Treasurer's responsibilities?
**Expected Answer**: Exercises general supervision over receipt, custody, and disbursement of funds; works with CPA for tax filings; collects dues; pays bills; maintains financial records; prepares annual financial report; submits reports to Internet Society.

### Q13: What does the Secretary do?
**Expected Answer**: Ensures proper notice of meetings, prepares meeting minutes, keeps and maintains corporate records and reports, and may authenticate records.

### Q14: Can officers be removed from office?
**Expected Answer**: Yes, the Board may remove an officer at any time with or without cause.

## Board of Directors

### Q15: How many directors must ISOC Hawaii have?
**Expected Answer**: Minimum of 3 directors, with the Board able to increase or decrease the number (but not below 3).

### Q16: How long do directors serve?
**Expected Answer**: Directors serve 3-year terms and may hold office for successive terms.

### Q17: Who elects the directors?
**Expected Answer**: Voting Members elect directors at the annual meeting of Members, or at special meetings held for that purpose.

### Q18: What powers does the Board have?
**Expected Answer**: All corporate powers to manage and control affairs and business, create committees, manage finances, and ensure compliance with laws and bylaws.

### Q19: Can directors be removed?
**Expected Answer**: Yes, Voting Members may remove one or more directors without cause at a properly called meeting.

## Meetings and Voting

### Q20: What is the quorum requirement for member meetings?
**Expected Answer**: 10% of voting members OR at least 10 members, whichever is greater.

### Q21: How much notice is required for member meetings?
**Expected Answer**: No fewer than 10 days and no more than 60 days before the meeting date.

### Q22: What is the quorum for Board meetings?
**Expected Answer**: A majority (more than half) of the directors in office.

### Q23: How often must the annual meeting be held?
**Expected Answer**: Once each tax year, at a time determined by the Board.

### Q24: Can members participate in meetings remotely?
**Expected Answer**: Yes, if authorized by the Board, members may participate via Internet, teleconference, or other electronic transmission technology.

### Q25: Is proxy voting allowed?
**Expected Answer**: Yes, if authorized by the Board in its sole discretion, members may appoint proxies to vote.

## Financial and Administrative

### Q26: Who sets the annual dues?
**Expected Answer**: The Executive Council (Board of Directors) fixes dues annually.

### Q27: Can the organization distribute profits to members?
**Expected Answer**: No, ISOC Hawaii shall not make any distributions to members, directors, or officers.

### Q28: Can the organization lend money to directors or officers?
**Expected Answer**: No, the organization shall not lend money to or guarantee obligations of directors or officers.

### Q29: When must the Hawaii annual report be filed?
**Expected Answer**: By March 31 of each year with the Hawaii Department of Commerce and Consumer Affairs.

### Q30: What tax year does ISOC Hawaii use?
**Expected Answer**: January 1 through December 31, or as the Board may otherwise determine.

## Committees

### Q31: What types of committees can ISOC Hawaii have?
**Expected Answer**: Two types: (1) Board committees that exercise Board authority and consist solely of directors, and (2) Advisory committees that don't exercise Board authority and may include non-Board members.

### Q32: Can committees make major organizational decisions?
**Expected Answer**: Board committees cannot authorize distributions, approve dissolution/merger, elect Board members, fill Board vacancies, or adopt/amend Articles or Bylaws.

## Amendments and Changes

### Q33: How can the bylaws be amended?
**Expected Answer**: By Board majority vote OR by Member 2/3 majority vote. Internet Society must approve bylaw changes before presenting to members for vote.

### Q34: What vote is required for member approval of amendments?
**Expected Answer**: At least 2/3 of the votes which Members present at the meeting or represented by proxy/ballot are entitled to cast.

## Dissolution

### Q35: How can ISOC Hawaii be dissolved?
**Expected Answer**: Requires unanimous agreement of the Executive Council plus majority vote of Members at a meeting with 30 days advance notice to all members.

### Q36: What happens to assets upon dissolution?
**Expected Answer**: Assets distributed first to Internet Society, a Chapter, and/or other 501(c)(3) organizations as determined by the Executive Council.

## Compliance and Legal

### Q37: Can ISOC Hawaii engage in political campaigns?
**Expected Answer**: No, the organization shall not participate or intervene in political campaigns on behalf of or in opposition to candidates for public office.

### Q38: Can ISOC Hawaii lobby for legislation?
**Expected Answer**: The organization shall not engage in substantial legislative activity (lobbying).

### Q39: What records must members be able to inspect?
**Expected Answer**: Articles, bylaws, meeting minutes (past 3 years), financial statements (past 3 years), list of directors and officers, and the most recent annual report filed with the state.

## Emergency Situations

### Q40: What emergency powers does ISOC Hawaii have?
**Expected Answer**: If a quorum cannot assemble due to catastrophe, the organization may modify succession lines, relocate offices, adjust meeting requirements, and take good faith actions to further ordinary business.

## Testing Instructions

1. **Bot Accuracy**: Ask each question and verify the response contains the expected information
2. **Context Understanding**: Test questions that require combining multiple bylaw sections
3. **Edge Cases**: Ask questions not directly covered in bylaws to test "I don't know" responses
4. **Clarity**: Verify responses are clear and well-formatted
5. **Citations**: Check if bot provides relevant article/section references when appropriate

## Complex Scenario Questions

### Q41: "I want to call a special member meeting. How do I do this?"
**Expected Answer**: Should explain the process including the 5% member requirement, written request to officer, 30-day notice requirement, and procedures.

### Q42: "Can the same person be President and Treasurer?"
**Expected Answer**: Yes, the same individual may hold more than one office, provided that not less than 2 persons shall be officers.

### Q43: "What happens if a director resigns mid-term?"
**Expected Answer**: Should explain the Board's power to fill vacancies and the process for doing so.

### Q44: "I'm not happy with how the Board is running things. What can I do?"
**Expected Answer**: Should explain member rights including inspection of records, calling special meetings, and the process for removing directors.

### Q45: "Can someone who lives on the mainland join as a voting member?"
**Expected Answer**: No, voting membership is limited to Internet Society members in the Hawaii geographic region. Mainland residents can only be non-voting members.

---

**Testing Notes:**
- Record any inaccurate or incomplete responses
- Test edge cases and ambiguous questions
- Verify the bot admits when information isn't in the bylaws
- Check response formatting and readability
- Ensure consistent terminology usage