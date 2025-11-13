# Xero Integration Test Guide

This guide provides comprehensive testing instructions for all Xero API integrations and services. Follow this guide systematically to ensure all components are working correctly.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Authentication Testing](#authentication-testing)
3. [Core API Class Testing](#core-api-class-testing)
4. [Invoice API Testing](#invoice-api-testing)
5. [Contact API Testing](#contact-api-testing)
6. [Item API Testing](#item-api-testing)
7. [Data Mapping Testing](#data-mapping-testing)
8. [Helper Functions Testing](#helper-functions-testing)
9. [Job Integration Testing](#job-integration-testing)
10. [Error Handling Testing](#error-handling-testing)
11. [End-to-End Workflow Testing](#end-to-end-workflow-testing)
12. [Performance Testing](#performance-testing)

---

## Prerequisites

Before starting tests, ensure:

1. **Xero Developer Account Setup**
   - Xero developer account created
   - Test organization set up in Xero
   - OAuth2 credentials obtained (Client ID, Client Secret)
   - Redirect URI configured: `http://your-domain/xero/callback/`
   - Required scopes granted: `offline_access accounting.transactions accounting.contacts accounting.settings`

2. **Environment Configuration**
   - `.env` file contains:
     ```
     XERO_CLIENT_ID=your_client_id
     XERO_CLIENT_SECRET=your_client_secret
     XERO_REDIRECT_URI=http://your-domain/xero/callback/
     XERO_SCOPES=offline_access accounting.transactions accounting.contacts accounting.settings
     DEBUG=True
     ```

3. **Database Setup**
   - Database migrations run: `python manage.py migrate`
   - Test data available (customers, jobs, inventory items)

4. **Test Data Preparation**
   - Create test customers in Xero test organization
   - Create test items in Xero test organization
   - Note down valid Xero Contact IDs and Item IDs for testing

---

## Authentication Testing

### Test 1: OAuth2 Authorization Flow

**Objective**: Verify OAuth2 authorization URL generation and redirect

**Steps**:
1. Navigate to: `http://localhost:8000/xero/authorize/F/` (for Fast Fix NZ)
2. Should redirect to Xero login page
3. After login, should redirect back to callback URL
4. Check callback receives `code` and `state` parameters

**Expected Results**:
- Authorization URL is correctly formatted
- Redirect works properly
- State parameter matches company source (F, H, or A)

**Manual Test**:
```bash
# Start Django server
python manage.py runserver

# Open browser and navigate to:
http://localhost:8000/xero/authorize/F/
```

**Automated Test**:
```python
# Test authorization URL generation
from xero_api.views.core import XeroAPI
from xero_api.models import CompanySource

xero_api = XeroAPI(CompanySource.FAST_FIX_NZ)
auth_url = xero_api.get_authorization_url()
assert "login.xero.com" in auth_url
assert "client_id" in auth_url
assert "redirect_uri" in auth_url
```

### Test 2: Token Exchange

**Objective**: Verify code-to-token exchange works

**Steps**:
1. Complete OAuth2 flow manually to get authorization code
2. Call callback endpoint with code and state
3. Verify token is stored in database

**Expected Results**:
- `XeroToken` record created in database
- `access_token` and `refresh_token` stored
- `expires_at` timestamp set correctly
- `company_source` matches state parameter

**Database Check**:
```python
from xero_api.models import XeroToken

token = XeroToken.objects.filter(company_source='F').first()
assert token is not None
assert token.access_token is not None
assert token.refresh_token is not None
assert token.expires_at is not None
```

### Test 3: Token Refresh

**Objective**: Verify automatic token refresh when expired

**Steps**:
1. Manually set `expires_at` to past time in database
2. Initialize `XeroAPI` with company source
3. Verify token is automatically refreshed

**Expected Results**:
- New access token obtained
- `expires_at` updated
- API calls succeed with new token

**Test Code**:
```python
from django.utils import timezone
from datetime import timedelta
from xero_api.models import XeroToken
from xero_api.views.core import XeroAPI

# Set token to expired
token = XeroToken.objects.get(company_source='F')
token.expires_at = timezone.now() - timedelta(hours=1)
token.save()

# Initialize API - should trigger refresh
xero_api = XeroAPI('F')
assert token.expires_at > timezone.now()
```

### Test 4: Invalid Company Source

**Objective**: Verify error handling for invalid company sources

**Steps**:
1. Try to authorize with invalid company source: `/xero/authorize/X/`
2. Try callback with invalid state parameter

**Expected Results**:
- Returns 400 error
- Error message indicates invalid company source

---

## Core API Class Testing

### Test 5: API Call with Valid Token

**Objective**: Verify basic API call functionality

**Steps**:
1. Ensure valid token exists for company source
2. Make a simple GET request (e.g., list contacts)
3. Verify response structure

**Expected Results**:
- API call succeeds
- Response contains expected data structure
- Status code is 200

**Test Code**:
```python
from xero_api.views.core import XeroAPI

xero_api = XeroAPI('F')
success, data = xero_api.api_call('get', 'Contacts')

assert success == True
assert 'Contacts' in data or isinstance(data, dict)
```

### Test 6: API Call Logging

**Objective**: Verify API calls are logged when `log_call=True`

**Steps**:
1. Make API call with `log_call=True`
2. Check `XeroLog` table for entry

**Expected Results**:
- `XeroLog` record created
- Contains sent payload
- Contains received response
- Contains status code

**Test Code**:
```python
from api.models import XeroLog
from xero_api.views.core import XeroAPI

xero_api = XeroAPI('F')
xero_api.api_call('get', 'Contacts', log_call=True)

log = XeroLog.objects.last()
assert log is not None
assert log.status_code == 200
```

### Test 7: API Call Error Handling

**Objective**: Verify error handling for failed API calls

**Steps**:
1. Make API call with invalid endpoint
2. Make API call with invalid payload
3. Verify error handling

**Expected Results**:
- Returns `(False, {"Error": "..."})`
- Error message is descriptive
- No exception raised

**Test Code**:
```python
from xero_api.views.core import XeroAPI

xero_api = XeroAPI('F')
success, data = xero_api.api_call('get', 'InvalidEndpoint')

assert success == False
assert 'Error' in data
```

### Test 8: Token Refresh on Unauthorized

**Objective**: Verify automatic token refresh on 401 errors

**Steps**:
1. Manually expire token
2. Make API call
3. Verify token refreshed and call retried

**Expected Results**:
- Token automatically refreshed
- API call retried with new token
- Call succeeds after refresh

---

## Invoice API Testing

### Test 9: Create Invoice

**Objective**: Verify invoice creation in Xero

**Steps**:
1. Prepare invoice data:
   ```python
   invoice_data = {
       "Type": "ACCREC",
       "Contact": {"ContactID": "valid-contact-id"},
       "Date": "2025-01-15",
       "DueDate": "2025-02-15",
       "LineItems": [
           {
               "Description": "Test Item",
               "Quantity": 1,
               "UnitAmount": 100.00,
               "AccountCode": "200"
           }
       ],
       "Status": "DRAFT"
   }
   ```
2. Call `create_invoice('F', invoice_data)`
3. Verify invoice created in Xero
4. Verify response contains InvoiceID

**Expected Results**:
- Returns `(True, {...})`
- Response contains `Invoices` array
- First invoice has `InvoiceID`
- Invoice visible in Xero dashboard

**Test Code**:
```python
from xero_api.views.invoices import create_invoice

success, data = create_invoice('F', invoice_data)
assert success == True
assert 'Invoices' in data
assert 'InvoiceID' in data['Invoices'][0]
```

### Test 10: Get Invoice

**Objective**: Verify retrieving invoice by ID

**Steps**:
1. Create invoice first (use InvoiceID from Test 9)
2. Call `get_invoice('F', invoice_id)`
3. Verify invoice data returned

**Expected Results**:
- Returns `(True, {...})`
- Response contains invoice details
- InvoiceID matches requested ID

**Test Code**:
```python
from xero_api.views.invoices import get_invoice

success, data = get_invoice('F', invoice_id)
assert success == True
assert 'Invoices' in data
assert data['Invoices'][0]['InvoiceID'] == invoice_id
```

### Test 11: Update Invoice

**Objective**: Verify invoice update functionality

**Steps**:
1. Create invoice first
2. Prepare update data:
   ```python
   update_data = {
       "Reference": "Updated Reference",
       "Status": "SUBMITTED"
   }
   ```
3. Call `update_invoice('F', invoice_id, update_data)`
4. Verify invoice updated in Xero

**Expected Results**:
- Returns `(True, {...})`
- Invoice updated in Xero
- Changes visible in Xero dashboard

**Test Code**:
```python
from xero_api.views.invoices import update_invoice

success, data = update_invoice('F', invoice_id, update_data)
assert success == True
```

### Test 12: List Invoices

**Objective**: Verify listing invoices with filters

**Steps**:
1. Call `list_invoices('F')` without params
2. Call `list_invoices('F', {'where': 'Status=="DRAFT"'})`
3. Verify results

**Expected Results**:
- Returns `(True, {...})`
- Response contains `Invoices` array
- Filters work correctly

**Test Code**:
```python
from xero_api.views.invoices import list_invoices

success, data = list_invoices('F')
assert success == True
assert 'Invoices' in data

# With filters
success, data = list_invoices('F', {'where': 'Status=="DRAFT"'})
assert success == True
```

### Test 13: Delete/Void Invoice

**Objective**: Verify invoice voiding functionality

**Steps**:
1. Create invoice first
2. Call `delete_invoice('F', invoice_id)`
3. Verify invoice voided in Xero

**Expected Results**:
- Returns `(True, {...})`
- Invoice status set to VOIDED
- Invoice visible as voided in Xero

**Test Code**:
```python
from xero_api.views.invoices import delete_invoice

success, data = delete_invoice('F', invoice_id)
assert success == True

# Verify status
success, invoice_data = get_invoice('F', invoice_id)
assert invoice_data['Invoices'][0]['Status'] == 'VOIDED'
```

### Test 14: Invoice with Line Items

**Objective**: Verify invoice creation with multiple line items

**Steps**:
1. Create invoice with multiple line items
2. Verify all line items included
3. Verify totals calculated correctly

**Expected Results**:
- All line items present
- Quantities and amounts correct
- Totals match expected values

---

## Contact API Testing

### Test 15: Create Contact

**Objective**: Verify contact creation in Xero

**Steps**:
1. Prepare contact data:
   ```python
   contact_data = {
       "Name": "Test Customer",
       "EmailAddress": "test@example.com",
       "Phones": [{"PhoneType": "DEFAULT", "PhoneNumber": "1234567890"}],
       "Addresses": [
           {
               "AddressType": "STREET",
               "AddressLine1": "123 Test St",
               "City": "Auckland",
               "PostalCode": "1010",
               "Country": "New Zealand"
           }
       ]
   }
   ```
2. Call `create_contact('F', contact_data)`
3. Verify contact created in Xero

**Expected Results**:
- Returns `(True, {...})`
- Response contains `Contacts` array
- Contact has `ContactID`
- Contact visible in Xero dashboard

**Test Code**:
```python
from xero_api.views.contacts import create_contact

success, data = create_contact('F', contact_data)
assert success == True
assert 'Contacts' in data
assert 'ContactID' in data['Contacts'][0]
```

### Test 16: Get Contact

**Objective**: Verify retrieving contact by ID

**Steps**:
1. Create contact first (use ContactID from Test 15)
2. Call `get_contact('F', contact_id)`
3. Verify contact data returned

**Expected Results**:
- Returns `(True, {...})`
- Response contains contact details
- ContactID matches requested ID

**Test Code**:
```python
from xero_api.views.contacts import get_contact

success, data = get_contact('F', contact_id)
assert success == True
assert 'Contacts' in data
assert data['Contacts'][0]['ContactID'] == contact_id
```

### Test 17: Update Contact

**Objective**: Verify contact update functionality

**Steps**:
1. Create contact first
2. Prepare update data:
   ```python
   update_data = {
       "Name": "Updated Customer Name",
       "EmailAddress": "updated@example.com"
   }
   ```
3. Call `update_contact('F', contact_id, update_data)`
4. Verify contact updated in Xero

**Expected Results**:
- Returns `(True, {...})`
- Contact updated in Xero
- Changes visible in Xero dashboard

### Test 18: Search Contacts

**Objective**: Verify contact search functionality

**Steps**:
1. Call `search_contacts('F', query='Test')`
2. Call `search_contacts('F', params={'where': 'IsCustomer==true'})`
3. Verify results

**Expected Results**:
- Returns `(True, {...})`
- Response contains matching contacts
- Search filters work correctly

**Test Code**:
```python
from xero_api.views.contacts import search_contacts

success, data = search_contacts('F', query='Test')
assert success == True
assert 'Contacts' in data
```

---

## Item API Testing

### Test 19: Create Item

**Objective**: Verify inventory item creation in Xero

**Steps**:
1. Prepare item data:
   ```python
   item_data = {
       "Code": "TEST-001",
       "Name": "Test Item",
       "Description": "Test Item Description",
       "PurchaseDetails": {
           "UnitPrice": 50.00,
           "AccountCode": "300"
       },
       "SalesDetails": {
           "UnitPrice": 100.00,
           "AccountCode": "400"
       },
       "IsTrackedAsInventory": True
   }
   ```
2. Call `create_item('F', item_data)`
3. Verify item created in Xero

**Expected Results**:
- Returns `(True, {...})`
- Response contains `Items` array
- Item has `ItemID`
- Item visible in Xero dashboard

**Test Code**:
```python
from xero_api.views.items import create_item

success, data = create_item('F', item_data)
assert success == True
assert 'Items' in data
assert 'ItemID' in data['Items'][0]
```

### Test 20: Get Item

**Objective**: Verify retrieving item by ID

**Steps**:
1. Create item first (use ItemID from Test 19)
2. Call `get_item('F', item_id)`
3. Verify item data returned

**Expected Results**:
- Returns `(True, {...})`
- Response contains item details
- ItemID matches requested ID

### Test 21: Update Item

**Objective**: Verify item update functionality

**Steps**:
1. Create item first
2. Prepare update data:
   ```python
   update_data = {
       "Name": "Updated Item Name",
       "SalesDetails": {
           "UnitPrice": 120.00
       }
   }
   ```
3. Call `update_item('F', item_id, update_data)`
4. Verify item updated in Xero

**Expected Results**:
- Returns `(True, {...})`
- Item updated in Xero
- Changes visible in Xero dashboard

### Test 22: Search Items

**Objective**: Verify item search functionality

**Steps**:
1. Call `search_items('F', query='TEST')`
2. Verify results

**Expected Results**:
- Returns `(True, {...})`
- Response contains matching items
- Search filters work correctly

**Test Code**:
```python
from xero_api.views.items import search_items

success, data = search_items('F', query='TEST')
assert success == True
assert 'Items' in data
```

---

## Data Mapping Testing

### Test 23: Pronto Customer to Xero Contact Mapping

**Objective**: Verify data transformation from Pronto to Xero format

**Steps**:
1. Create Pronto customer data structure:
   ```python
   pronto_customer = {
       "name": "Test Customer",
       "email": "test@example.com",
       "phone": "1234567890",
       "customer_code": "CUST001",
       "address": {
           "street": "123 Test St",
           "city": "Auckland",
           "state": "Auckland",
           "postal_code": "1010",
           "country": "New Zealand"
       }
   }
   ```
2. Call `map_pronto_customer_to_xero_contact(pronto_customer)`
3. Verify mapping correct

**Expected Results**:
- Returns Xero contact format
- All fields mapped correctly
- Addresses formatted correctly

**Test Code**:
```python
from xero_api.data_mapping import map_pronto_customer_to_xero_contact

xero_contact = map_pronto_customer_to_xero_contact(pronto_customer)
assert xero_contact['Name'] == pronto_customer['name']
assert xero_contact['EmailAddress'] == pronto_customer['email']
assert len(xero_contact['Addresses']) == 2  # STREET and POBOX
```

### Test 24: Pronto Sales Order to Xero Invoice Mapping

**Objective**: Verify sales order to invoice mapping

**Steps**:
1. Create Pronto sales order data:
   ```python
   pronto_sales_order = {
       "order_number": "SO-001",
       "customer_code": "CUST001",
       "date": "2025-01-15",
       "due_date": "2025-02-15",
       "reference": "Test Order",
       "line_items": [
           {
               "description": "Item 1",
               "quantity": 2,
               "unit_price": 100.00,
               "item_code": "ITEM-001"
           }
       ]
   }
   ```
2. Call `map_pronto_sales_order_to_xero_invoice(pronto_sales_order)`
3. Verify mapping correct

**Expected Results**:
- Returns Xero invoice format
- Line items mapped correctly
- Dates formatted correctly

**Test Code**:
```python
from xero_api.data_mapping import map_pronto_sales_order_to_xero_invoice

xero_invoice = map_pronto_sales_order_to_xero_invoice(pronto_sales_order)
assert xero_invoice['Type'] == 'ACCREC'
assert xero_invoice['InvoiceNumber'] == pronto_sales_order['order_number']
assert len(xero_invoice['LineItems']) == 1
```

### Test 25: Pronto Inventory to Xero Item Mapping

**Objective**: Verify inventory to item mapping

**Steps**:
1. Create Pronto inventory data:
   ```python
   pronto_inventory = {
       "item_code": "ITEM-001",
       "description": "Test Item",
       "purchase_price": 50.00,
       "selling_price": 100.00
   }
   ```
2. Call `map_pronto_inventory_to_xero_item(pronto_inventory)`
3. Verify mapping correct

**Expected Results**:
- Returns Xero item format
- Purchase and sales details mapped correctly

### Test 26: Reverse Mapping (Xero to Pronto)

**Objective**: Verify reverse data transformation

**Steps**:
1. Test `map_xero_contact_to_pronto_customer()`
2. Test `map_xero_invoice_to_pronto_sales_order()`
3. Test `map_xero_item_to_pronto_inventory()`

**Expected Results**:
- All reverse mappings work correctly
- Data structure matches Pronto format

---

## Helper Functions Testing

### Test 27: call_xero_api Helper

**Objective**: Verify helper function works correctly

**Steps**:
1. Call `call_xero_api('F', 'get', 'Contacts', data_key='Contacts')`
2. Verify returns data correctly

**Expected Results**:
- Returns contacts list directly
- Error handling works

**Test Code**:
```python
from api.views.xero_helpers import call_xero_api

contacts = call_xero_api('F', 'get', 'Contacts', data_key='Contacts')
assert isinstance(contacts, list) or isinstance(contacts, dict)
```

### Test 28: call_xero_api_list Helper

**Objective**: Verify list helper always returns list

**Steps**:
1. Call `call_xero_api_list('F', 'get', 'Contacts', data_key='Contacts')`
2. Verify always returns list

**Expected Results**:
- Always returns list, even for single item

**Test Code**:
```python
from api.views.xero_helpers import call_xero_api_list

contacts = call_xero_api_list('F', 'get', 'Contacts', data_key='Contacts')
assert isinstance(contacts, list)
```

### Test 29: call_xero_api_with_errors Helper

**Objective**: Verify error reporting helper

**Steps**:
1. Call with valid request
2. Call with invalid request
3. Verify error reporting

**Expected Results**:
- Returns status, errors, and response
- Validation errors captured

**Test Code**:
```python
from api.views.xero_helpers import call_xero_api_with_errors

status, errors, data = call_xero_api_with_errors('F', 'get', 'Contacts', data_key='Contacts')
assert isinstance(status, bool)
assert isinstance(errors, list)
```

---

## Job Integration Testing

### Test 30: Create Job Sales Order in Xero

**Objective**: Verify job-to-invoice creation workflow

**Prerequisites**:
- Valid job exists with:
  - `quote_status = ACCEPTED`
  - `status != JOB_COMPLETE`
  - Customer with valid `pronto_customer_code`
  - Job inventory items

**Steps**:
1. Call API endpoint: `POST /api/job/{job_id}/raise-sales-order-in-xero/`
2. Verify invoice created in Xero
3. Verify job updated with `xero_invoice_id`

**Expected Results**:
- Returns success status
- Invoice created in Xero
- Job has `xero_invoice_id` set
- Invoice contains all job line items

**Test Code**:
```python
from job.views.xero_integration import raise_job_sales_order_in_xero
from job.models import Job

job = Job.objects.filter(quote_status=Job.QuoteStatus.ACCEPTED).first()
status, response = raise_job_sales_order_in_xero(user, job.id)

assert status == 200
assert job.xero_invoice_id is not None
```

### Test 31: Job Validation

**Objective**: Verify job validation before creating invoice

**Test Cases**:
1. Job doesn't exist → Should return 404
2. Job already has `xero_invoice_id` → Should return error
3. Job status wrong → Should return error
4. User lacks permission → Should return error
5. Customer not found → Should return error

**Expected Results**:
- All validation checks work correctly
- Appropriate error messages returned

### Test 32: Job Invoice Data Building

**Objective**: Verify invoice data built correctly from job

**Steps**:
1. Create job with inventory items and notes
2. Call `_build_xero_invoice_data(job, customer)`
3. Verify invoice structure

**Expected Results**:
- Invoice contains all inventory items
- Notes with `add_to_invoice=True` included
- Dates and references correct

---

## Error Handling Testing

### Test 33: Invalid Company Source

**Objective**: Verify error handling for invalid company sources

**Steps**:
1. Try API calls with invalid company source
2. Verify appropriate errors returned

**Expected Results**:
- Clear error messages
- No exceptions raised

### Test 34: Missing Token

**Objective**: Verify handling when token doesn't exist

**Steps**:
1. Delete token from database
2. Try to initialize XeroAPI
3. Verify error handling

**Expected Results**:
- Exception raised with clear message
- No crashes

### Test 35: Expired Token

**Objective**: Verify handling of expired tokens

**Steps**:
1. Set token to expired
2. Make API call
3. Verify automatic refresh

**Expected Results**:
- Token automatically refreshed
- API call succeeds

### Test 36: API Rate Limiting

**Objective**: Verify handling of rate limit errors

**Steps**:
1. Make many rapid API calls
2. Verify rate limit handling

**Expected Results**:
- Rate limit errors handled gracefully
- Appropriate retry logic

### Test 37: Network Errors

**Objective**: Verify handling of network failures

**Steps**:
1. Simulate network failure
2. Verify error handling

**Expected Results**:
- Connection errors caught
- Appropriate error messages

---

## End-to-End Workflow Testing

### Test 38: Complete Customer Sync Workflow

**Objective**: Test full customer synchronization workflow

**Steps**:
1. Create customer in local database
2. Sync customer to Xero
3. Verify customer in Xero
4. Update customer locally
5. Sync update to Xero
6. Verify update in Xero

**Expected Results**:
- Customer created in Xero
- Updates synced correctly
- Data consistent between systems

### Test 39: Complete Invoice Creation Workflow

**Objective**: Test full invoice creation from job

**Steps**:
1. Create job with customer and inventory
2. Accept quote
3. Create invoice in Xero
4. Verify invoice in Xero
5. Verify job linked to invoice
6. Update invoice status
7. Verify updates reflected

**Expected Results**:
- Complete workflow succeeds
- All data synchronized
- No data loss

### Test 40: Multi-Company Testing

**Objective**: Verify functionality across all company sources

**Steps**:
1. Test with company source 'F' (Fast Fix NZ)
2. Test with company source 'H' (Hydraulink NZ)
3. Test with company source 'A' (Hydraulink AU)
4. Verify tokens stored separately

**Expected Results**:
- Each company source works independently
- Tokens stored per company
- No cross-contamination

---

## Performance Testing

### Test 41: API Response Times

**Objective**: Measure API response times

**Steps**:
1. Measure time for various API calls
2. Compare with Xero API documentation limits
3. Identify bottlenecks

**Expected Results**:
- Response times within acceptable limits
- No significant performance issues

**Test Code**:
```python
import time
from xero_api.views.invoices import list_invoices

start = time.time()
success, data = list_invoices('F')
end = time.time()

response_time = end - start
assert response_time < 5.0  # Should be under 5 seconds
```

### Test 42: Concurrent Requests

**Objective**: Test handling of concurrent API requests

**Steps**:
1. Make multiple simultaneous API calls
2. Verify all complete successfully
3. Check for race conditions

**Expected Results**:
- All requests complete
- No data corruption
- Token refresh handled correctly

### Test 43: Large Data Sets

**Objective**: Test with large amounts of data

**Steps**:
1. List invoices with many records
2. List contacts with many records
3. Verify pagination works if implemented

**Expected Results**:
- Large datasets handled correctly
- No memory issues
- Performance acceptable

---

## Test Checklist

Use this checklist to track your testing progress:

### Authentication
- [ ] OAuth2 authorization flow
- [ ] Token exchange
- [ ] Token refresh
- [ ] Invalid company source handling

### Core API
- [ ] Valid API calls
- [ ] API call logging
- [ ] Error handling
- [ ] Token refresh on unauthorized

### Invoices
- [ ] Create invoice
- [ ] Get invoice
- [ ] Update invoice
- [ ] List invoices
- [ ] Delete/void invoice
- [ ] Invoice with line items

### Contacts
- [ ] Create contact
- [ ] Get contact
- [ ] Update contact
- [ ] Search contacts

### Items
- [ ] Create item
- [ ] Get item
- [ ] Update item
- [ ] Search items

### Data Mapping
- [ ] Customer to contact mapping
- [ ] Sales order to invoice mapping
- [ ] Inventory to item mapping
- [ ] Reverse mappings

### Helper Functions
- [ ] call_xero_api
- [ ] call_xero_api_list
- [ ] call_xero_api_with_errors

### Job Integration
- [ ] Create job sales order
- [ ] Job validation
- [ ] Invoice data building

### Error Handling
- [ ] Invalid company source
- [ ] Missing token
- [ ] Expired token
- [ ] Rate limiting
- [ ] Network errors

### End-to-End
- [ ] Customer sync workflow
- [ ] Invoice creation workflow
- [ ] Multi-company testing

### Performance
- [ ] API response times
- [ ] Concurrent requests
- [ ] Large data sets

---

## Test Data Reference

### Valid Test Data Examples

**Company Sources**:
- `'F'` - Fast Fix NZ
- `'H'` - Hydraulink NZ
- `'A'` - Hydraulink AU

**Sample Contact Data**:
```python
{
    "Name": "Test Customer",
    "EmailAddress": "test@example.com",
    "Phones": [{"PhoneType": "DEFAULT", "PhoneNumber": "1234567890"}],
    "Addresses": [{
        "AddressType": "STREET",
        "AddressLine1": "123 Test St",
        "City": "Auckland",
        "PostalCode": "1010",
        "Country": "New Zealand"
    }]
}
```

**Sample Invoice Data**:
```python
{
    "Type": "ACCREC",
    "Contact": {"ContactID": "contact-id"},
    "Date": "2025-01-15",
    "DueDate": "2025-02-15",
    "LineItems": [{
        "Description": "Test Item",
        "Quantity": 1,
        "UnitAmount": 100.00,
        "AccountCode": "200"
    }],
    "Status": "DRAFT"
}
```

**Sample Item Data**:
```python
{
    "Code": "TEST-001",
    "Name": "Test Item",
    "Description": "Test Item Description",
    "PurchaseDetails": {
        "UnitPrice": 50.00,
        "AccountCode": "300"
    },
    "SalesDetails": {
        "UnitPrice": 100.00,
        "AccountCode": "400"
    }
}
```

---

## Troubleshooting

### Common Issues

1. **"No Xero access token available"**
   - Solution: Complete OAuth2 flow first

2. **"Invalid company source"**
   - Solution: Use valid company source: 'F', 'H', or 'A'

3. **"Failed to exchange code for token"**
   - Solution: Check credentials in settings
   - Verify redirect URI matches Xero app configuration

4. **"Unauthorized" errors**
   - Solution: Token may be expired, check token refresh logic
   - Verify scopes granted in Xero app

5. **"Contact not found" errors**
   - Solution: Ensure contact exists in Xero before referencing

---

## Notes

- Always test in Xero test/demo organization first
- Keep test data separate from production data
- Document any issues found during testing
- Update this guide as new features are added
- Consider creating automated test suite based on this guide

---

## Next Steps

After completing all tests:

1. Create automated test suite
2. Set up continuous integration
3. Document any issues found
4. Update production deployment plan
5. Prepare user acceptance testing plan

