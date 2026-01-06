# Test15

public class MT1xxParser {
    
    private final ISO15022Parser headerParser;
    
    public MT1xxParser(ISO15022Parser headerParser) {
        this.headerParser = headerParser;
    }
    
    /**
     * Parse MT103 - Single Customer Credit Transfer.
     * Uses Prowide native sequence methods for clean parsing.
     */
    public MT1xxValueObject parseMT103(String message) {
        MT1xxValueObject vo = new MT1xxValueObject("103");
        
        try {
            // Parse header
            ISO15022Header header = headerParser.parseHeader(message);
            vo.setHeader(header);
            
            // Parse using Prowide native MT103 class
            MT103 mt103 = MT103.parse(message);
            
            // :20: Sender's Reference (Mandatory)
            parseField20(mt103, vo);
            
            // :23B: Bank Operation Code (Mandatory)
            parseField23B(mt103, vo);
            
            // :23E: Instruction Code (Optional)
            parseField23E(mt103, vo);
            
            // :32A: Value Date/Currency/Amount (Mandatory)
            parseField32A(mt103, vo);
            
            // :50a: Ordering Customer (Mandatory) - can be 50A, 50F, or 50K
            parseOrderingCustomer(mt103, vo);
            
            // :51A: Sending Institution (Optional)
            parseField51A(mt103, vo);
            
            // :52a: Ordering Institution (Optional)
            parseOrderingInstitution(mt103, vo);
            
            // :53a: Sender's Correspondent (Optional)
            parseSendersCorrespondent(mt103, vo);
            
            // :54a: Receiver's Correspondent (Optional)
            parseReceiversCorrespondent(mt103, vo);
            
            // :55a: Third Reimbursement Institution (Optional)
            parseThirdReimbursement(mt103, vo);
            
            // :56a: Intermediary Institution (Optional)
            parseIntermediaryInstitution(mt103, vo);
            
            // :57a: Account With Institution (Optional)
            parseAccountWithInstitution(mt103, vo);
            
            // :59a: Beneficiary Customer (Mandatory)
            parseBeneficiaryCustomer(mt103, vo);
            
            // :70: Remittance Information (Optional)
            parseField70(mt103, vo);
            
            // :71A: Details of Charges (Mandatory)
            parseField71A(mt103, vo);
            
            // :72: Sender to Receiver Info (Optional)
            parseField72(mt103, vo);
            
            // :77B: Regulatory Reporting (Optional)
            parseField77B(mt103, vo);
            
            // Build the wire instruction string from all parsed fields
            String wireInst = buildWireInst(vo);
            vo.getWireVO().setCdWireInst(wireInst);
            
            // Set message type metadata
            vo.getWireVO().setCdSwiftMsgType("MT103");
            vo.getWireVO().setMtString("MT103");
            vo.getWireVO().setComments("system -SWIFT -SWIFT MT103");
            
            // Set header fields
            if (header != null) {
                vo.getWireVO().setSenderBic(header.getSenderBic());
                vo.getWireVO().setReceiverBic(header.getReceiverBic());
                vo.getWireVO().setCdUETR(header.getUETR());
            }
            
            log.info("Parsed MT103: ref={}, amount={} {}", 
                vo.getSenderReference_20_M().getSendersRef(),
                vo.getValueDateCurrencyAmount_32A_M().getAmount(),
                vo.getValueDateCurrencyAmount_32A_M().getCurrency());
            
        } catch (Exception e) {
            log.error("Error parsing MT103: {}", e.getMessage(), e);
        }
        
        return vo;
    }
    
    // ========================
    // Field Parsing Methods
    // ========================
    
    private void parseField20(MT103 mt103, MT1xxValueObject vo) {
        Field20 field = mt103.getField20();
        if (field != null) {
            String value = field.getValue();
            var f20 = vo.getSenderReference_20_M();
            
            f20.setFullString(value);
            f20.setSendersRef(value);
            f20.setSet(true);
            // Set cdWireInst - matches Viper pattern
            f20.setCdWireInst("Sender Reference= " + value + " ");
            
            // Also set on WireVO
            vo.getWireVO().setCdSwiftRefNum(value);
        }
    }
    
    private void parseField23B(MT103 mt103, MT1xxValueObject vo) {
        Field23B field = mt103.getField23B();
        if (field != null) {
            String value = field.getValue();
            var f23b = vo.getBankOperationCode_23B_M();
            
            f23b.setFullString(value);
            f23b.setBankOperationCode(value);
            f23b.setSet(true);
            f23b.setCdWireInst("Bank Operation Code= " + value + " ");
        }
    }
    
    private void parseField23E(MT103 mt103, MT1xxValueObject vo) {
        // MT103 can have multiple 23E fields - get first one
        Field23E field = mt103.getField23E();
        if (field != null) {
            String value = field.getValue();
            var f23e = vo.getInstructionCode_23E_O();
            
            f23e.setFullString(value);
            f23e.setInstructionCode(value);
            f23e.setSet(true);
            f23e.setCdWireInst("Instruction Code= " + value + " ");
        }
    }
    
    private void parseField32A(MT103 mt103, MT1xxValueObject vo) {
        Field32A field = mt103.getField32A();
        if (field != null) {
            var f32a = vo.getValueDateCurrencyAmount_32A_M();
            
            f32a.setFullString(field.getValue());
            f32a.setValueDate(field.getDate());
            f32a.setCurrency(field.getCurrency());
            
            try {
                String amountStr = field.getAmount();
                if (amountStr != null) {
                    // SWIFT uses comma as decimal separator
                    amountStr = amountStr.replace(",", ".");
                    f32a.setAmount(new BigDecimal(amountStr));
                }
            } catch (NumberFormatException e) {
                log.warn("Could not parse amount from Field32A: {}", field.getAmount());
                f32a.setAmount(BigDecimal.ZERO);
            }
            
            f32a.setSet(true);
            f32a.setCdWireInst("Value Date= " + field.getDate() + 
                " Currency= " + field.getCurrency() + 
                " Amount= " + f32a.getAmount() + " ");
            
            // Set on WireVO - MT103 uses IN fields (receiving payment)
            vo.getWireVO().setCdCcyIn(field.getCurrency());
            vo.getWireVO().setMnyIn(f32a.getAmount().toString());
            vo.getWireVO().setCdMnyValueDate(field.getDate());
        }
    }
    
    private void parseOrderingCustomer(MT103 mt103, MT1xxValueObject vo) {
        var f50 = vo.getOrderingCustomer_50a_M();
        
        // Try 50K first (most common)
        Field50K field50K = mt103.getField50K();
        if (field50K != null) {
            parseField50(f50, "50K", field50K.getAccount(), field50K.getNameAndAddress(), vo);
            return;
        }
        
        // Try 50A
        Field50A field50A = mt103.getField50A();
        if (field50A != null) {
            parseField50(f50, "50A", field50A.getAccount(), field50A.getBIC(), vo);
            return;
        }
        
        // Try 50F
        Field50F field50F = mt103.getField50F();
        if (field50F != null) {
            parseField50(f50, "50F", field50F.getAccount(), field50F.getNameAndAddress(), vo);
        }
    }
    
    private void parseField50(MT1xxValueObject.OrderingCustomer f50, String tag, 
                              String account, String nameAndAddress, MT1xxValueObject vo) {
        f50.setTag(":" + tag + ":");
        f50.setAccount(account != null ? account : "");
        f50.setNameAndAddress(nameAndAddress != null ? nameAndAddress : "");
        
        StringBuilder fullString = new StringBuilder();
        if (account != null && !account.isEmpty()) {
            fullString.append("/").append(account);
        }
        if (nameAndAddress != null) {
            if (fullString.length() > 0) fullString.append("\n");
            fullString.append(nameAndAddress);
        }
        f50.setFullString(fullString.toString());
        f50.setSet(true);
        f50.setCdWireInst("Ordering Customer= " + fullString.toString().replace("\n", " ") + " ");
        
        // Extract cdClient from account (first 8 characters per Viper logic)
        if (account != null && account.length() >= 8) {
            String cdClient = account.substring(0, 8);
            f50.setCdClient(cdClient);
            vo.getWireVO().setCdClient(cdClient);
        } else if (account != null) {
            f50.setCdClient(account);
            vo.getWireVO().setCdClient(account);
        }
    }
    
    private void parseField51A(MT103 mt103, MT1xxValueObject vo) {
        Field51A field = mt103.getField51A();
        if (field != null) {
            var f51a = vo.getSendingInstitution_51A_O();
            
            f51a.setFullString(field.getValue());
            f51a.setBic(field.getBIC());
            f51a.setSet(true);
            f51a.setCdWireInst("Sending Institution= " + field.getBIC() + " ");
        }
    }
    
    private void parseOrderingInstitution(MT103 mt103, MT1xxValueObject vo) {
        var f52 = vo.getOrderingInstitution_52a_O();
        
        // Try 52A first
        Field52A field52A = mt103.getField52A();
        if (field52A != null) {
            f52.setTag(":52A:");
            f52.setFullString(field52A.getValue());
            f52.setBic(field52A.getBIC());
            f52.setSet(true);
            f52.setCdWireInst("Ordering Institution= " + field52A.getBIC() + " ");
            return;
        }
        
        // Try 52D
        Field52D field52D = mt103.getField52D();
        if (field52D != null) {
            f52.setTag(":52D:");
            f52.setFullString(field52D.getValue());
            f52.setNameAndAddress(field52D.getNameAndAddress());
            f52.setSet(true);
            f52.setCdWireInst("Ordering Institution= " + 
                field52D.getNameAndAddress().replace("\n", " ") + " ");
        }
    }
    
    private void parseSendersCorrespondent(MT103 mt103, MT1xxValueObject vo) {
        var f53 = vo.getSendersCorrespondent_53a_O();
        
        Field53A field53A = mt103.getField53A();
        if (field53A != null) {
            f53.setTag(":53A:");
            f53.setFullString(field53A.getValue());
            f53.setBic(field53A.getBIC());
            f53.setSet(true);
            f53.setCdWireInst("Senders Correspondent= " + field53A.getBIC() + " ");
            return;
        }
        
        Field53B field53B = mt103.getField53B();
        if (field53B != null) {
            f53.setTag(":53B:");
            f53.setFullString(field53B.getValue());
            f53.setSet(true);
            f53.setCdWireInst("Senders Correspondent= " + field53B.getValue() + " ");
        }
    }
    
    private void parseReceiversCorrespondent(MT103 mt103, MT1xxValueObject vo) {
        var f54 = vo.getReceiversCorrespondent_54a_O();
        
        Field54A field54A = mt103.getField54A();
        if (field54A != null) {
            f54.setTag(":54A:");
            f54.setFullString(field54A.getValue());
            f54.setBic(field54A.getBIC());
            f54.setSet(true);
            f54.setCdWireInst("Receivers Correspondent= " + field54A.getBIC() + " ");
            return;
        }
        
        Field54B field54B = mt103.getField54B();
        if (field54B != null) {
            f54.setTag(":54B:");
            f54.setFullString(field54B.getValue());
            f54.setSet(true);
            f54.setCdWireInst("Receivers Correspondent= " + field54B.getValue() + " ");
        }
    }
    
    private void parseThirdReimbursement(MT103 mt103, MT1xxValueObject vo) {
        var f55 = vo.getThirdReimbursementInstitution_55a_O();
        
        Field55A field55A = mt103.getField55A();
        if (field55A != null) {
            f55.setFullString(field55A.getValue());
            f55.setBic(field55A.getBIC());
            f55.setSet(true);
            f55.setCdWireInst("Third Reimbursement Institution= " + field55A.getBIC() + " ");
        }
    }
    
    private void parseIntermediaryInstitution(MT103 mt103, MT1xxValueObject vo) {
        var f56 = vo.getIntermediaryInstitution_56a_O();
        
        Field56A field56A = mt103.getField56A();
        if (field56A != null) {
            f56.setTag(":56A:");
            f56.setFullString(field56A.getValue());
            f56.setBic(field56A.getBIC());
            f56.setSet(true);
            f56.setCdWireInst("Intermediary Institution= " + field56A.getBIC() + " ");
            return;
        }
        
        Field56D field56D = mt103.getField56D();
        if (field56D != null) {
            f56.setTag(":56D:");
            f56.setFullString(field56D.getValue());
            f56.setNameAndAddress(field56D.getNameAndAddress());
            f56.setSet(true);
            f56.setCdWireInst("Intermediary Institution= " + 
                field56D.getNameAndAddress().replace("\n", " ") + " ");
        }
    }
    
    private void parseAccountWithInstitution(MT103 mt103, MT1xxValueObject vo) {
        var f57 = vo.getAccountWithInstitution_57a_O();
        
        Field57A field57A = mt103.getField57A();
        if (field57A != null) {
            f57.setTag(":57A:");
            f57.setFullString(field57A.getValue());
            f57.setBic(field57A.getBIC());
            f57.setSet(true);
            f57.setCdWireInst("Account With Institution= " + field57A.getBIC() + " ");
            return;
        }
        
        Field57D field57D = mt103.getField57D();
        if (field57D != null) {
            f57.setTag(":57D:");
            f57.setFullString(field57D.getValue());
            f57.setNameAndAddress(field57D.getNameAndAddress());
            f57.setSet(true);
            f57.setCdWireInst("Account With Institution= " + 
                field57D.getNameAndAddress().replace("\n", " ") + " ");
        }
    }
    
    private void parseBeneficiaryCustomer(MT103 mt103, MT1xxValueObject vo) {
        var f59 = vo.getBeneficiaryCustomer_59a_M();
        
        // Try 59 (no letter suffix) first
        Field59 field59 = mt103.getField59();
        if (field59 != null) {
            f59.setTag(":59:");
            f59.setAccount(field59.getAccount());
            f59.setNameAndAddress(field59.getNameAndAddress());
            buildBeneficiaryFullString(f59, field59.getAccount(), field59.getNameAndAddress());
            f59.setSet(true);
            return;
        }
        
        // Try 59A
        Field59A field59A = mt103.getField59A();
        if (field59A != null) {
            f59.setTag(":59A:");
            f59.setAccount(field59A.getAccount());
            f59.setBic(field59A.getBIC());
            f59.setFullString(field59A.getValue());
            f59.setSet(true);
            f59.setCdWireInst("Beneficiary Customer= " + field59A.getBIC() + " ");
            return;
        }
        
        // Try 59F
        Field59F field59F = mt103.getField59F();
        if (field59F != null) {
            f59.setTag(":59F:");
            f59.setAccount(field59F.getAccount());
            f59.setNameAndAddress(field59F.getNameAndAddress());
            buildBeneficiaryFullString(f59, field59F.getAccount(), field59F.getNameAndAddress());
            f59.setSet(true);
        }
    }
    
    private void buildBeneficiaryFullString(MT1xxValueObject.BeneficiaryCustomer f59, 
                                            String account, String nameAndAddress) {
        StringBuilder fullString = new StringBuilder();
        if (account != null && !account.isEmpty()) {
            fullString.append("/").append(account);
        }
        if (nameAndAddress != null) {
            if (fullString.length() > 0) fullString.append("\n");
            fullString.append(nameAndAddress);
        }
        f59.setFullString(fullString.toString());
        f59.setCdWireInst("Beneficiary Customer= " + 
            fullString.toString().replace("\n", " ") + " ");
    }
    
    private void parseField70(MT103 mt103, MT1xxValueObject vo) {
        Field70 field = mt103.getField70();
        if (field != null) {
            var f70 = vo.getRemittanceInformation_70_O();
            
            f70.setFullString(field.getValue());
            f70.setNarrative(field.getValue());
            f70.setSet(true);
            f70.setCdWireInst("Remittance Information= " + 
                field.getValue().replace("\n", " ") + " ");
        }
    }
    
    private void parseField71A(MT103 mt103, MT1xxValueObject vo) {
        Field71A field = mt103.getField71A();
        if (field != null) {
            var f71a = vo.getDetailsOfCharges_71A_M();
            
            f71a.setFullString(field.getValue());
            f71a.setDetailsOfCharges(field.getValue());
            f71a.setSet(true);
            f71a.setCdWireInst("Details Of Charges= " + field.getValue() + " ");
        }
    }
    
    private void parseField72(MT103 mt103, MT1xxValueObject vo) {
        Field72 field = mt103.getField72();
        if (field != null) {
            var f72 = vo.getSenderToReceiverInfo_72_O();
            
            f72.setFullString(field.getValue());
            f72.setNarrative(field.getValue());
            f72.setSet(true);
            f72.setCdWireInst("Sender To Receiver Info= " + 
                field.getValue().replace("\n", " ") + " ");
        }
    }
    
    private void parseField77B(MT103 mt103, MT1xxValueObject vo) {
        Field77B field = mt103.getField77B();
        if (field != null) {
            var f77b = vo.getRegulatoryReporting_77B_O();
            
            f77b.setFullString(field.getValue());
            f77b.setNarrative(field.getValue());
            f77b.setSet(true);
            f77b.setCdWireInst("Regulatory Reporting= " + 
                field.getValue().replace("\n", " ") + " ");
        }
    }
    
    // ========================
    // Wire Instruction Builder
    // ========================
    
    /**
     * Build cdWireInst string from all parsed MT103 fields.
     * This concatenates each field's cdWireInst in the correct order,
     * matching the C# Viper behavior.
     */
    public String buildWireInst(MT1xxValueObject vo) {
        StringBuilder sb = new StringBuilder();
        
        // Field order matches C# Viper MT1xxValueObject.buildWireInst()
        appendIfSet(sb, vo.getSenderReference_20_M());
        appendIfSet(sb, vo.getBankOperationCode_23B_M());
        appendIfSet(sb, vo.getInstructionCode_23E_O());
        appendIfSet(sb, vo.getValueDateCurrencyAmount_32A_M());
        appendIfSet(sb, vo.getOrderingCustomer_50a_M());
        appendIfSet(sb, vo.getSendingInstitution_51A_O());
        appendIfSet(sb, vo.getOrderingInstitution_52a_O());
        appendIfSet(sb, vo.getSendersCorrespondent_53a_O());
        appendIfSet(sb, vo.getReceiversCorrespondent_54a_O());
        appendIfSet(sb, vo.getThirdReimbursementInstitution_55a_O());
        appendIfSet(sb, vo.getIntermediaryInstitution_56a_O());
        appendIfSet(sb, vo.getAccountWithInstitution_57a_O());
        appendIfSet(sb, vo.getBeneficiaryCustomer_59a_M());
        appendIfSet(sb, vo.getRemittanceInformation_70_O());
        appendIfSet(sb, vo.getDetailsOfCharges_71A_M());
        appendIfSet(sb, vo.getSenderToReceiverInfo_72_O());
        appendIfSet(sb, vo.getRegulatoryReporting_77B_O());
        
        return sb.toString().trim();
    }
    
    /**
     * Helper to append cdWireInst from a field object if it's set.
     * Uses reflection-like approach with interface to get cdWireInst.
     */
    private void appendIfSet(StringBuilder sb, Object field) {
        if (field == null) return;
        
        try {
            var isSetMethod = field.getClass().getMethod("isSet");
            var getCdWireInstMethod = field.getClass().getMethod("getCdWireInst");
            
            Boolean isSet = (Boolean) isSetMethod.invoke(field);
            if (Boolean.TRUE.equals(isSet)) {
                String wireInst = (String) getCdWireInstMethod.invoke(field);
                if (wireInst != null && !wireInst.isEmpty()) {
                    sb.append(wireInst);
                }
            }
        } catch (Exception e) {
            // Field doesn't have required methods, skip
            log.trace("Field {} doesn't support cdWireInst extraction", 
                field.getClass().getSimpleName());
        }
    }
}
