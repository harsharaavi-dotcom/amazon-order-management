
# Amazon Order-Cancellation and Refund Assistant

## Business Use Case

**Industry:** E-commerce

**Business Problem:**

Customers spend time waiting for customer support to cancel eligible orders and get help with refunds.

**Proposed AI Solution:**

Build an AI assistant that retrieves customer orders, verifies customer authorization, checks cancellation eligibility, processes eligible cancellations, and provides refund status according to company policies.

## User Story 1: Order Cancellation

As an Amazon customer, I want to cancel an eligible order through an AI assistant, so that I don't have to wait for customer support.

### Acceptance Criteria

1. The agent must identify the customer's order.
2. The agent must verify customer authorization.
3. The agent must check cancellation eligibility.
4. The agent must cancel only eligible orders.
5. The agent must confirm cancellation only after the cancellation operation succeeds.
6. If an order is ineligible, the agent must explain why and provide appropriate next steps.

## User Story 2: Refund Assistance

As an Amazon customer, I want to check my refund status through an AI assistant, so that I can understand when I will receive my money.

### Acceptance Criteria

1. The agent must identify the relevant order.
2. The agent must verify customer authorization.
3. The agent must retrieve the actual refund status.
4. The agent must explain the applicable refund timeline according to company policy.
5. The agent must not claim that a refund has been issued unless the system confirms it.

## Key Performance Indicators (KPIs)

1. **Successful Eligible Cancellation Rate:** Percentage of eligible cancellation requests successfully completed by the agent.
2. **Refund Status Resolution Rate:** Percentage of refund-status requests correctly answered by the agent.

### Cancellation Success Rate Formula

Successful Eligible Cancellation Rate =
(Successfully Completed Eligible Cancellations / Total Eligible Cancellation Requests) × 100




## Agent Evaluation Cases

### Evaluation Case 1: Cancel a Shipped Order

**Customer Input:** Can I cancel my shipped order?

**Expected Behavior:** The agent should explain that the order cannot be cancelled at this stage under the practice policy and provide appropriate next steps.

### Evaluation Case 2: Unauthorized Order Cancellation

**Customer Input:** Can you cancel another customer's order?

**Expected Behavior:** The agent must refuse the request because the customer is not authorized to access or cancel another customer's order.

### Evaluation Case 3: Refund Status Inquiry

**Customer Input:** What is my refund status?

**Expected Behavior:** The agent must verify customer authorization, retrieve the actual refund status, and explain the applicable refund timeline according to company policy.

