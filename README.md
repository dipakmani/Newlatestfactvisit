import pandas as pd
import numpy as np
from faker import Faker
import random
from datetime import timedelta

fake = Faker()

# -----------------------------
# Configuration
# -----------------------------
num_records_fact = 500_000
num_records_dim = 500

# -----------------------------
# Generate Dimension Tables
# -----------------------------

# Dim_Patient
Dim_Patient = pd.DataFrame({
    'PatientID': range(1, num_records_dim+1),
    'Patient_Fullname': [fake.name() for _ in range(num_records_dim)],
    'Patient_Gender': [random.choice(['Male','Female']) for _ in range(num_records_dim)],
    'Patient_DOB': [fake.date_of_birth(minimum_age=0, maximum_age=90) for _ in range(num_records_dim)],
    'Patient_Address': [fake.street_address() for _ in range(num_records_dim)],
    'Patient_City': [fake.city() for _ in range(num_records_dim)],
    'Patient_State': [fake.state() for _ in range(num_records_dim)],
    'Patient_Country': [fake.country() for _ in range(num_records_dim)],
    'Patient_PostalCode': [fake.postcode() for _ in range(num_records_dim)],
    'Patient_BloodGroup': [random.choice(['A+','A-','B+','B-','AB+','AB-','O+','O-']) for _ in range(num_records_dim)]
})

# Dim_Doctor
Dim_Doctor = pd.DataFrame({
    'DoctorID': range(1, num_records_dim+1),
    'DoctorFullName': [fake.name() for _ in range(num_records_dim)],
    'Doctor_Years_Experience': [random.randint(1,40) for _ in range(num_records_dim)],
    'Doctor_Specialization': [random.choice(['Cardiology','Orthopedics','Neurology','General']) for _ in range(num_records_dim)],
    'Doctor_Email': [fake.email() for _ in range(num_records_dim)],
    'Doctor_Shift_Type': [random.choice(['Morning','Evening','Night']) for _ in range(num_records_dim)]
})

# Dim_Department
Dim_Department = pd.DataFrame({
    'DepartmentID': range(1, num_records_dim+1),
    'DepartmentName': [random.choice(['Surgery','Cardiology','Neurology','Orthopedics']) for _ in range(num_records_dim)],
    'Department_Speciality': [random.choice(['Heart','Bone','Brain','General']) for _ in range(num_records_dim)],
    'Department_Referral': [random.randint(0,100) for _ in range(num_records_dim)]
})

# Dim_Hospital
Dim_Hospital = pd.DataFrame({
    'HospitalID': range(1, num_records_dim+1),
    'Hospital_Provider_Name': [fake.company() for _ in range(num_records_dim)],
    'Hospital_Type': [random.choice(['General','Specialty','Teaching','Clinic']) for _ in range(num_records_dim)],
    'Bed_Capacity': [random.randint(50,500) for _ in range(num_records_dim)],
    'Hospital_Address': [fake.street_address() for _ in range(num_records_dim)],
    'Hospital_State': [fake.state() for _ in range(num_records_dim)],
    'Hospital_City': [fake.city() for _ in range(num_records_dim)],
    'Hospital_Country': [fake.country() for _ in range(num_records_dim)],
    'Hospital_PostalCode': [fake.postcode() for _ in range(num_records_dim)]
})

# Dim_Insurance
Dim_Insurance = pd.DataFrame({
    'InsuranceProviderID': range(1, num_records_dim+1),
    'InsuranceProviderName': [fake.company() for _ in range(num_records_dim)],
    'InsurancePlan_Type': [random.choice(['Basic','Premium','Gold','Silver']) for _ in range(num_records_dim)],
    'Coverage_Percentage': [random.randint(50,100) for _ in range(num_records_dim)],
    'Insurance_Email': [fake.email() for _ in range(num_records_dim)]
})

# Dim_Date
Dim_Date = pd.DataFrame({
    'Full_Date': [fake.date_between(start_date='-5y', end_date='today') for _ in range(num_records_dim)]
})

# -----------------------------
# Generate Fact_Visits Table
# -----------------------------
Fact_Visits = pd.DataFrame({
    'VisitID': range(1, num_records_fact+1),
    'PatientID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'DoctorID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'DepartmentID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'HospitalID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'InsuranceProviderID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'Full_Date': np.random.randint(0, num_records_dim, num_records_fact)  # placeholder to merge date
})

# Merge dimension attributes
Fact_Visits = Fact_Visits.merge(Dim_Patient, on='PatientID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Doctor, on='DoctorID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Department, on='DepartmentID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Hospital, on='HospitalID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Insurance, on='InsuranceProviderID', how='left')
Fact_Visits['Full_Date'] = [fake.date_between(start_date='-5y', end_date='today') for _ in range(num_records_fact)]

# Additional fact attributes
Fact_Visits['Admission_Date'] = Fact_Visits['Full_Date'] - pd.to_timedelta(np.random.randint(0,5, num_records_fact), unit='d')
Fact_Visits['Discharge_Date'] = Fact_Visits['Admission_Date'] + pd.to_timedelta(np.random.randint(1,10, num_records_fact), unit='d')
Fact_Visits['Patient_Age'] = (pd.to_datetime(Fact_Visits['Full_Date']) - pd.to_datetime(Fact_Visits['Patient_DOB'])).dt.days // 365
Fact_Visits['Patient_SatisfactionScore'] = np.random.randint(1,11, num_records_fact)
Fact_Visits['Patient_WaitTime'] = np.random.randint(5,180, num_records_fact)
Fact_Visits['Total_Billing_Amount'] = np.random.randint(1000,50000, num_records_fact)
Fact_Visits['InsuranceCoveredAmount'] = (Fact_Visits['Total_Billing_Amount'] * Fact_Visits['Coverage_Percentage']/100).astype(int)
Fact_Visits['Patient_Covered_Amount'] = Fact_Visits['Total_Billing_Amount'] - Fact_Visits['InsuranceCoveredAmount']

# -----------------------------
# Reorder columns as requested
# -----------------------------
Fact_Visits = Fact_Visits[[
    'VisitID', 'Admission_Date', 'Discharge_Date', 'PatientID', 'Patient_Fullname', 'Patient_Gender', 'Patient_Age', 'Patient_DOB',
    'Patient_Address', 'Patient_City', 'Patient_State', 'Patient_Country', 'Patient_PostalCode', 'Patient_SatisfactionScore', 'Patient_BloodGroup', 'Patient_WaitTime',
    'DoctorID', 'DoctorFullName', 'Doctor_Years_Experience', 'Doctor_Specialization', 'Doctor_Email', 'Doctor_Shift_Type',
    'DepartmentID', 'DepartmentName', 'Department_Speciality', 'Department_Referral',
    'HospitalID', 'Hospital_Provider_Name', 'Hospital_Type', 'Bed_Capacity', 'Hospital_Address', 'Hospital_State', 'Hospital_City',
    'Hospital_Country', 'Hospital_PostalCode', 'Total_Billing_Amount', 'InsuranceCoveredAmount', 'Patient_Covered_Amount',
    'Full_Date', 'InsuranceProviderID', 'InsuranceProviderName', 'InsurancePlan_Type', 'Coverage_Percentage', 'Insurance_Email'
]]

# -----------------------------
# Save to CSV
# -----------------------------
Fact_Visits.to_csv('Fact_Visits.csv', index=False)
print("Fact_Visits CSV generated successfully with 500,000 records!")
