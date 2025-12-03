# QA Testing Portfolio - avto.pro Search Functionality

## 📋 Project Overview

This repository contains comprehensive QA testing documentation for the search functionality of [avto.pro](https://avto.pro) - Ukraine's largest automotive parts marketplace.

**Duration:** December 2025  
**Type:** Manual Testing + API Analysis  
**Tools Used:** Chrome DevTools, Postman, Microsoft Word

---

## 🎯 Project Scope

Testing of the main search functionality including:
- Search by article number
- Search by VIN code
- Search by brand/model
- Filters (price, type, region)
- UI/UX elements
- API endpoint analysis

---

## 📁 Documentation Structure

### 1. User Stories (10)
Detailed user scenarios covering all search functionality aspects:
- Search by article number
- Search by VIN code
- Search by brand and model
- Price filtering
- Part type filtering
- Search results display
- Sorting functionality
- Region filtering
- Search history
- Auto-suggestions

### 2. Test Checklist (30 test cases)
Comprehensive test cases covering:
- **UI/UX** - Interface elements and user experience
- **Functionality** - Core search features
- **Filters** - All filter combinations
- **Validation** - Input validation and edge cases
- **Performance** - Response time and loading
- **Cross-browser** - Chrome, Firefox, Safari compatibility
- **Responsive** - Mobile and tablet versions

### 3. Bug Reports (5+)
Detailed bug reports with:
- Bug ID and severity classification
- Priority level
- Environment details (OS, browser, resolution)
- Steps to reproduce
- Expected vs actual results
- Screenshots and console logs

### 4. Testing Process Description
Documentation of:
- Testing sequence and methodology
- Testing approaches (Black Box, Exploratory, Functional)
- Information sources and standards
- Tools and instruments used

### 5. API Endpoint Analysis
Technical analysis including:
- API endpoint identification via Chrome DevTools
- Postman testing attempt and results
- Security analysis (404 response explanation)
- API protection evaluation
- Potential testing scenarios

---

## 🛠 Tools & Technologies

- **Chrome DevTools** - Network analysis, console inspection, element inspection
- **Postman** - API endpoint testing
- **Microsoft Word** - Documentation and reporting
- **Lightshot** - Screenshot capture for bug reports
- **Multiple Browsers** - Cross-browser testing (Chrome, Firefox, Safari)

---

## 📊 Testing Approach

### Methodologies Applied:
- **Black Box Testing** - Testing without knowledge of internal implementation
- **Exploratory Testing** - Simultaneous learning and test design
- **Functional Testing** - Verification of functional requirements
- **Usability Testing** - User experience evaluation
- **API Testing** - Technical endpoint analysis

### Coverage:
- ✅ Positive scenarios
- ✅ Negative scenarios
- ✅ Boundary value testing
- ✅ Security considerations
- ✅ Performance evaluation

---

## 🔍 Key Findings

### Critical Issues:
- Search fails with Cyrillic characters in article numbers
- VIN code search doesn't recognize formats with spaces

### Major Issues:
- Incorrect display of large result sets (>1000 items)
- Price filter doesn't persist after page refresh

### Minor Issues:
- Auto-suggestions appear with 5+ second delay

### Positive Findings:
- ✅ API endpoint is properly secured (404 response to unauthorized access)
- ✅ Strong protection against unauthorized data scraping
- ✅ CORS policy correctly implemented

---

## 📄 Deliverables

- `Тестове_завдання_QA_avto_pro.docx` - Complete testing documentation (Ukrainian)
- Screenshots of testing process
- Postman 404 response demonstration

---

## 💡 Skills Demonstrated

- Manual testing expertise
- Test documentation creation (User Stories, Test Cases, Bug Reports)
- API analysis and security evaluation
- Chrome DevTools proficiency
- Postman usage for API testing
- Understanding of web security principles
- Cross-browser testing
- Professional documentation skills

---

## 📧 Contact

For questions or collaboration opportunities:
- GitHub: https://github.com/VETERAN1945
- LinkedIn: https://www.linkedin.com/in/maximum-badula-0a60b7271/
- Email: max234189@gmail.com

---

## 📝 License

This documentation is created for portfolio purposes and demonstrates QA testing skills.

---

**Note:** This is a portfolio project demonstrating QA testing capabilities. All testing was performed on the publicly available avto.pro website.
