# Test15

// :20: Sender's Reference
vo.getSenderReference_20_M().setCdWireInst("SenderReference= " + f20.getValue() + "\n");

// :23B: Bank Operation Code - NO SPACES
vo.getBankOperationCode_23B_M().setCdWireInst("BankOperationCode= " + f23b.getValue() + "\n");

// :32A: Value Date/Currency/Amount - MATCH PROD FORMAT
if (f32a != null) {
    vo.getValueDateCurrencyAmount_32A_M().setCdWireInst(
        "ValueDateCurrencyInterbankSettleAmount: valueDate=" + f32a.getDate() + "\n" +
        "currency= " + f32a.getCurrency() + "\n" +
        "InterbankSettleAmount=" + f32a.getAmount() + "\n");
}

// :50a: Ordering Customer - NO "Account=" label, just the value
vo.getOrderingCustomer_50a_M().setCdWireInst(
    "OrderingCustomer=" + f50k.getValue().replace("\n", " ") + "\n");

// :52a: Ordering Institution (if present)
if (f52a != null) {
    vo.getOrderingInstitution_52a_O().setCdWireInst(
        "OrderingInstitution: PartyIdentifier=" + f52a.getBIC() + "\n");
}

// :53a: Sender's Correspondent (if present)
Field53A f53a = mt103.getField53A();
if (f53a != null) {
    vo.getSendersCorrespondent_53a_O().setCdWireInst(
        "SendersCorrespondent: PartyIdentifier=" + 
        (f53a.getAccount() != null ? f53a.getAccount() : f53a.getBIC()) + "\n");
}

// :57a: Account With Institution (if present)
if (f57a != null) {
    vo.getAccountWithInstitution_57a_O().setCdWireInst(
        "AccountWithInstitution: PartyIdentifier=" + 
        (f57a.getAccount() != null ? f57a.getAccount() : "//" + f57a.getBIC()) + "\n");
}

// :59a: Beneficiary Customer
vo.getBeneficiaryCustomer_59a_M().setCdWireInst(
    "BeneficiaryCustomer: Account= " + (account != null ? account : "") + "\n" +
    "NameAndAddress= " + (nameAndAddress != null ? nameAndAddress.replace("\n", " ") : "") + "\n");

// :70: Remittance Information - NO "Narrative=" label
vo.getRemittanceInformation_70_O().setCdWireInst(
    "RemittanceInformation=" + f70.getValue().replace("\n", " ") + "\n");

// :71A: Details of Charges - NO SPACES
vo.getDetailsOfCharges_71A_M().setCdWireInst("DetailsOfCharges=" + f71a.getValue() + "\n");
