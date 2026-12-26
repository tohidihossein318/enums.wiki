```
public enum ContractPackageStatus
{
    [Display(Name = "تکمیل نشده")]
    NoPackageSet = 1,

    [Display(Name = "معتبر")]
    Valid = 2,

    [Display(Name = "منقضی شده")]
    Expired = 3,

    [Display(Name = "نیازمند تغییر")]
    Deprecated = 4
}






public enum AssignmentTaskType
{
    Unknown = 0,
    CartableAdminReviewBamanChecking = 1,
    CartableAdminReviewWaitToActivate = 2
}





public enum DiscountScopeEnum
{
    PurchasePackageBySaleAgent = 1,
    PurchasePackageFromWebsite = 2,
    PackageRenewalByOwner = 4,
    PackageRenewalBySaleAgent = 8,
    PackageRenewalByAdmin = 16
}




public enum DailyReportAggregationState
{
    NotCompleted = 0,
    ReadyToSend = 1,
    Sent = 2
}





public enum ExpiringStoreAssigneeType
{
    Unknown = 0,
    Agent = 10,
    Support = 20
}

public enum ExpiringStoreAssignOperationType
{
    Unknown = 0,
    Assign = 10,
    Unassign = 20
}

public enum ExpiringStoreAssigneeCreationReasonType
{
    Unknown = 0,
    UserDemand = 10,
    Expiry = 20
}








public enum OrderStatus
{
    Initial = 1,
    Completed = 2,
    Canceled = 3,
    Expired = 4,
    Faulted = 5
}




public enum ExpiringStoreOrderStatus
{
    Unknown = 0,
    Initiate = 1,
    Paid = 2,
    Canceled = 3
}





public enum SurveyStatus
{
    Initial = 1,
    Ready = 2,
    Verified = 4,
    Rejected = 8,
    Completed = 16
}




enum BcsSmsCategoryType
{
  Unknown = 0,
  Normal = 1,
  BirthDay = 2,
  ThanksForShopping = 3,
  Welcome = 4,
  VasDailyReport = 5,
  RegionalMapSelection = 6,
  RegionalRadial = 7,
  RegionalFixedRecipients = 8,
  RegionalEbcomService = 9,
  PurchaseDiscountCampaignStarted = 21, // 0x00000015
  PurchaseDiscountCode = 22, // 0x00000016
  PurchaseDiscountReminder = 23, // 0x00000017
  PurchaseDiscountCodeUse = 24, // 0x00000018
  GeneralCampaignStarted = 25, // 0x00000019
  PreAssignedDiscountCode = 26, // 0x0000001A
  PreAssignedDiscountReminder = 27, // 0x0000001B
  PreAssignedDiscountCodeUse = 28, // 0x0000001C
  LowCreditAlert = 41, // 0x00000029
  PosVisitCard = 51, // 0x00000033
  PosQuick1 = 52, // 0x00000034
  PosQuick2 = 53, // 0x00000035
}





public enum MessageStatus
{
    ReadyToSend = 1,
    Sent = 2,
    Expired = 3,
    Canceled = 4,
    Failed = 5,
    NeedToRetry = 6,
    WrongOriginatorOwner = 7,
    Pending = 8,
    Sending = 9,
    SentWaitingForResult = 10,
}





public enum BcsSendStatus
{
    SentToAggregator = 1,
    RejectedByAggregator,
    AggregatorSent,
    Delivered,
    NotDelivered,
    ProcessFailed
}






enum SendStatus
{
    WaitToConfirm = 1,
    RejectedByOperator = 2,
    ReadyToSend = 3,
    Cancel = 4,
    Sending = 5,
    SentToAggregator = 6,
    RejectedByAggregator = 7,
    AggregatorSent = 8,
    Delivered = 9,
    NotDelivered = 10,
    ProcessFailed = 11
}




public enum ProcessStatusEnum
{
    Initiate = 1,
    CartableGroupProcessStart = 2,
    Paid = 3,
    BamanAccepted = 4,
    SepAccepted = 5,
    Completed = 6,
    ShahkarAccepted = 7
}





public enum FailureReason {

    [Display(Name = "تراکنش قبلا پردازش شده")]
    ExistedProcess = 1,
    [Display(Name = "مشکل در تسویه")]
    Settlement = 2,
    [Display(Name = "در انتظار پردازش")]
    ZeroPartnerPercentage = 3,
    [Display(Name = "درصد همکاری صفر وارد شده")]
    ZeroManexPercentage = 4,
    [Display(Name = "مشکل در ایجاد فاکتور")]
    TrandocFailed = 5,
    [Display(Name = "طلاعات فاکتور موجود نیست")]
    TranDocHasNoId = 6,
    [Display(Name = "مشکل در اطلاعات کسب و کار")]
    PartnerFailed = 7,
    [Display(Name = "اطلاعات کسب و کار موجود نیست")]
    PartnerHasNoData = 8,
    [Display(Name = "کسب و کار غیرفعال است")]
    PartnerDisable = 9,
    [Display(Name = "اطلاعات کسب و کار با گزارش بانک همخوانی ندارد")]
    PartnerSharingTypeIsNotCompatibleWithAmount = 10,
    [Display(Name = "نوع کسب و کار معتبر نمی باشد")]
    InvalidPartnerTypeForProcess = 11,
    [Display(Name = "اطلاعات کاربر موجود نیست")]
    UserHasNoData = 12,
    [Display(Name = "پردازش کاربر با مشکل مواجه شد")]
    UserFailed = 13,
    [Display(Name = "مشکل در محاسبه مقدار منکس")]
    CalculateManexProblem = 14,
    [Display(Name = "مشکل در کسب منکس")]
    EarnManexProblem = 15,
    [Display(Name = "فرآیند تخفیف با مشکل مواجه شد")]
    DiscountWalletProblem = 16,
    [Display(Name = "عدم تطبیق تاریخ ثبت کارت با تاریخ تراکنش")]
    CreateCardAndTransactionDateNotValid = 17,
    [Display(Name = "درصد طرف سوم صفر وارد شده")]
    ThirdPartyPercentageIsZero = 18,
    [Display(Name = "تراکنش قبلا پردازش شده تامین")]
    ExistedProcessTaamin = 19,
    [Display(Name = "مشکل در تسویه تامین")]
    SettlementTaamin = 20,
    [Display(Name = "در انتظار پردازش تامین")]
    ZeroPartnerPercentageTaamin = 21,
    [Display(Name = "درصد همکاری صفر وارد شده تامین")]
    ZeroManexPercentageTaamin = 22,
    [Display(Name = "مشکل در ایجاد فاکتور تامین")]
    TrandocFailedTaamin = 23,
    [Display(Name = "طلاعات فاکتور موجود نیست تامین")]
    TranDocHasNoIdTaamin = 24,
    [Display(Name = "مشکل در اطلاعات کسب و کار تامین")]
    PartnerFailedTaamin = 25,
    [Display(Name = "اطلاعات کسب و کار موجود نیست تامین")]
    PartnerHasNoDataTaamin = 26,
    [Display(Name = "کسب و کار غیرفعال است تامین")]
    PartnerDisableTaamin = 27,
    [Display(Name = "اطلاعات کسب و کار با گزارش بانک همخوانی ندارد تامین")]
    PartnerSharingTypeIsNotCompatibleWithAmountTaamin = 28,
    [Display(Name = "نوع کسب و کار معتبر نمی باشد تامین")]
    InvalidPartnerTypeForProcessTaamin = 29,
    [Display(Name = "اطلاعات کاربر موجود نیست تامین")]
    UserHasNoDataTaamin = 30,
    [Display(Name = "پردازش کاربر با مشکل مواجه شد تامین")]
    UserFailedTaamin = 31,
    [Display(Name = "مشکل در محاسبه مقدار منکس تامین")]
    CalculateManexProblemTaamin = 32,
    [Display(Name = "مشکل در کسب منکس تامین")]
    EarnManexProblemTaamin = 33,
    [Display(Name = "فرآیند تخفیف با مشکل مواجه شد تامین")]
    DiscountWalletProblemTaamin = 34,
    [Display(Name = "عدم تطبیق تاریخ ثبت کارت با تاریخ تراکنش تامین")]
    CreateCardAndTransactionDateNotValidTaamin = 35,
    [Display(Name = "درصد طرف سوم صفر وارد شده تامین")]
    ThirdPartyPercentageIsZeroTaamin = 36
}


enum TotalSendStatus
{
    WaitToConfirm = 1,
    RejectedByOperator = 2,
    ReadyToSend = 3,
    Cancel = 4,
    Sending = 5,
    SentToAggregator = 6,
    RejectedByAggregator = 7,
    AggregatorSent = 8,
    Delivered = 9,
    Deleted = 10,
    Draft = 11,
    ProcessFailed = 12
}




ContractStatusEnum
{
    Initiate = 1,
    Accepted = 2,
    Signed = 3
}









ContractPaymentStatusEnum
{
    [Display(Name = "نامشخص")]
    Unknown = 0,

    [Display(Name = "در انتظار پرداخت")]
    WaitForPay = 1,

    [Display(Name = "پرداخت شده")]
    Paid = 2,

    [Display(Name = "دستور بازپرداخت صادر شده")]
    IssedRefundOrder = 3,

    [Display(Name = "بازپرداخت شده")]
    Refunded = 4
}




enum TemplateType
{
  Default,
  Normal,
  ThanksForShopping,
  HappyBirthDay,
  Welcome,
  Survey,
  CompleteAccount,
}





enum MessageType
{
    Normal = 1,
    BirthDay = 2,
    ThanksForShopping = 3,
    Welcome = 4,
    VasDailyReport = 5,
    RegionalMapSelection = 6,
    RegionalRadial = 7
}





enum FinancialStatusEnum
{
    Initiate = 0,
    WaitingForPayToAgent = 1,
    PaidToAgent = 2,
    IssuedPayOrderToAgent = 3
}





enum BcsContactEntrancePoint
{
  App = 0,
  Pos = 1
}







public enum VoucherItemStatus : byte
{
    Free = 1,
    Sold,
    Expired,
    Lock
}




public enum OrderPackageStatus
    {
        Reserved,
        Succeed,
        Failed,
    }





public enum TransactionStatus
    {
        Pending = 0,
        Success = 1,
        Failed = 2,
        Reversed = 3,
        Canceled = 4,
        MustReversedManually = 5
    }



public enum UsedVoucherStatus {
        [Display(Name = "استفاده شده")]
        Used = 1,
        [Display(Name = "منقضی شده")]
        Expire = 2,
        [Display(Name = "قبلا استفاده شده")]
        UsedBefore = 3,
        [Display(Name = "کدهای استفاده شده بیش از حد مجاز است")]
        BatchLimitationFailure = 4,
        [Display(Name = "کدهای استفاده شده در یک روز بیش از حد مجاز است")]
        UserDailyLimitationFailure = 5,
        [Display(Name = "خطا در عملیات")]
        WalletFailure = 6,
        [Display(Name = "برای شخص دیگری است")]
        NotValidUser = 7
    }




-- invite baman
public enum ProcessState
    {
        Active,
        CardNotExist,
        InviterNotExist,
        Terminate
    }


public enum InvoiceOrderType
{
    [Display(Name = "خرید اشتراک اولیه")]
    CustomerContract = 1,
    [Display(Name = "تمدید اشتراک")]
    CustomerContractExtension,
    [Display(Name = "شارژ پیامک")]
    SmsCharge,
    [Display(Name = "تسویه بازاریاب")]
    SaleSettlement,
    [Display(Name = "عودت وجه ثبت نام")]
    MerchantRefund,
    [Display(Name = "خرید اشتراک اولیه از وبسایت")]
    CustomerContractFromWebsite,
    [Display(Name = "عودت وجه اشتراک اولیه از وبسایت")]
    CustomerContractFromWebsiteRefund
}
```