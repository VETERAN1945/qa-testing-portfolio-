# Test Case Example

## TC-001: Search by Article Number

**Category:** Functionality  
**Priority:** High

**Preconditions:**
- User is on avto.pro homepage
- Search field is visible and active

**Steps:**
1. Navigate to https://avto.pro
2. Locate the main search field
3. Enter valid article number: "06J115403Q"
4. Click search button or press Enter

**Expected Result:**
- Search executes successfully
- Results page displays parts matching the article number
- Results show: part name, price, seller, availability

**Actual Result:**
✅ Pass - Results display correctly with matching parts

---

## BUG-001: Search Fails with Cyrillic Article Numbers

**Severity:** Major  
**Priority:** High

**Environment:**
- OS: Windows 10
- Browser: Chrome 120
- Resolution: 1920x1080

**Steps to Reproduce:**
1. Open https://avto.pro
2. Enter article number with Cyrillic characters: "АБВ123456"
3. Click search button

**Expected Result:**
System should either:
- Find parts with matching article number, OR
- Display "No results found" message

**Actual Result:**
Error message appears: "Invalid search query"

**Impact:**
Users cannot search for parts with Cyrillic article numbers, limiting search functionality for Ukrainian/Russian manufacturers.

**Screenshot:** [Would be attached]

---

## API Testing Example

**Endpoint Attempted:**
```
GET https://avto.pro/api/search?query=06J115403Q
```

**Result:**
```
Status: 404 Not Found
Response Time: 144ms
```

**Analysis:**
API endpoint is protected and requires:
- Valid user session/cookies
- Authentication token
- Proper headers

**Conclusion:**
✅ Good security practice - prevents unauthorized data scraping
