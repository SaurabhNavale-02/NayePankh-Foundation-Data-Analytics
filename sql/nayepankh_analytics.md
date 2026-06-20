SELECT COUNT(*) FROM campaigns;
SELECT COUNT(*) FROM donations;
SELECT COUNT(*) FROM beneficiaries;
SELECT COUNT(*) FROM volunteers;






--Total NGO Overview
SELECT
(SELECT COUNT(*) FROM beneficiaries) AS total_beneficiaries,
(SELECT COUNT(*) FROM volunteers) AS total_volunteers,
(SELECT COUNT(*) FROM campaigns) AS total_campaigns,
(SELECT SUM(amount) FROM donations) AS total_donations;

--Beneficiaries by Support Type
SELECT support_type,
       COUNT(*) AS beneficiaries
FROM beneficiaries
GROUP BY support_type
ORDER BY beneficiaries DESC;

--Beneficiaries by City
SELECT city,
       COUNT(*) AS beneficiaries
FROM beneficiaries
GROUP BY city
ORDER BY beneficiaries DESC;


--Donation by Donor Type
SELECT donor_type,
       SUM(amount) AS total_amount
FROM donations
GROUP BY donor_type;

--Top 10 Donors
SELECT donor_id,
       SUM(amount) AS total_donated
FROM donations
GROUP BY donor_id
ORDER BY total_donated DESC
LIMIT 10;


--Donation Trend
SELECT
DATE_TRUNC('month', donation_date) AS month,
SUM(amount) AS total_donation
FROM donations
GROUP BY month
ORDER BY month;

--Campaign Performance
SELECT campaign_type,
       SUM(beneficiaries_served) AS total_served
FROM campaigns
GROUP BY campaign_type
ORDER BY total_served DESC;

--Volunteer Contribution
SELECT role,
       SUM(total_hours) AS total_hours
FROM volunteers
GROUP BY role
ORDER BY total_hours DESC;

--Active vs Inactive Volunteers
SELECT active_status,
       COUNT(*)
FROM volunteers
GROUP BY active_status;

--Campaign ROI Indicator
SELECT
campaign_type,
ROUND(
SUM(campaign_cost)::numeric /
NULLIF(SUM(beneficiaries_served),0),
2
) AS cost_per_beneficiary
FROM campaigns
GROUP BY campaign_type
ORDER BY cost_per_beneficiary;




--Monthly Donation Trend

SELECT
DATE_TRUNC('month', donation_date) AS month,
SUM(amount) AS total_donation
FROM donations
GROUP BY month
ORDER BY month;

--Campaign Performance
SELECT campaign_type,
SUM(beneficiaries_served) AS total_served
FROM campaigns
GROUP BY campaign_type
ORDER BY total_served DESC;

--Volunteer Contribution
SELECT role,
SUM(total_hours) AS total_hours
FROM volunteers
GROUP BY role
ORDER BY total_hours DESC;
