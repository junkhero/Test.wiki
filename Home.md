# Voice Call 적용 가이드

## 1. 선언
**Sample Type: default**
```
var voiceCallService: VoiceCallService = .init(action: .rejectedSignupWhenEDD)
 ```
**Sample type: Support**
```
lazy var voiceCallService: VoiceCallService = { [weak self] in .init(action: .support, errorReciver: self?.viewModel.outputs.error) }()
```

## 2. Parameter
### action
```
enum  ActionTypeCode: String, Codable {
	case  support = "L001" // support 전용
	case  cardActivationBlocked = "L002" // 카드 활성화 블럭 된 경우
	case  disabledCardForever = "L003" // card 영구 비활성화 
	case  controversialTransaction = "L004" // 논란의 여지가 있는 거래
	case reissueCard = "L005" // 카드 재 발급
	case  rejectedSignupWhenEDD = "L006" // EDD 중 가입 거절
	case  rejectedUserInfoChangeReview = "L007" // 정보 변경 리뷰 거절
	case  changeInterestRate = "L008" // 이자율 변경

} 
```
-- errorReciver
```
BehaviorRelay<ResultError>
```
ex: viewModel.outputs.error

## 3. 적용 Sample 

```
extension SupportViewController {
    
    func bindContactUsCellDrivers(from cell: UITableViewCell) {
        guard let cell = cell as? SupportContactUsCell else { return }
        serviceButtonDriveOn(cell).disposed(by: disposeBag)
        supportBotButtonDriveOn(cell).disposed(by: disposeBag)
    }
    
    func serviceButtonDriveOn(_ cell: SupportContactUsCell) -> Disposable {
        return cell.callServiceButtonDriver
            .drive(onNext: { [weak self] in
                guard let self = self else { return }
                self.prepareVoiceCallService()
                return
            })
    }
}

extension SupportViewController {
    func prepareVoiceCallService() {
        voiceCallService.availableServicesNotification
        .subscribe(onNext: { [weak self] avaiables in
            self?.showCallServiceActionSheet(avaiables.map { $0.title })
        }).disposed(by: self.disposeBag)
    }
    func showCallServiceActionSheet(_ titles: [String]) {
        showActionSheet(
        actionsTitle: titles,
        actionHandler: { [weak self] index, _ in
            switch index {
            case 0: self?.voiceCallService.tryCallByLandline()
            case 1: self?.voiceCallService.tryCallByLINEApp()
			default: self?.voiceCallService.tryCallByDefaultCase()
            }
        })
    }
}
```

