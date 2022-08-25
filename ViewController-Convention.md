## ViewController 정의

```swift
import UIKit

final class ViewController: UIViewController {

    // MARK: - Property

    private let text: String = ""
    private let isShowing: Bool = true

    // MARK: - View

    private lazy var button: UIButton = { 
        $0.translatesAutoresizingMaskIntoConstraints = false
        return $0
    }(UIButton())

    // MARK: - Life Cycle

    override func viewDidLoad() {
        super.viewDidLoad()

        setupLayout()
        attribute()
    }

    // MARK: - Method

    private func attribute() {
        // 배경위에 올리는 요소들 (배경색, 버튼 등)
        setupButton()
    }

    private func layout() {
       
    }
    
    private func setupButton() {

    }
...
}

extension ViewController {

}

// MARK: - UICollectionViewDelegate

extension ViewController {

}

```