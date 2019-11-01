// Copyright © 2019 Zilly, Inc. All rights reserved.

final class ZLGoldCupAnimator {
    static func show(on view: UIView) {
        let cupView = CupView(frame: CGRect(x: 400, y: 0, width: 32, height: 32))
        view.addSubview(cupView)
        view.bringSubviewToFront(cupView)
        CATransaction.begin()
        CATransaction.setCompletionBlock({
            cupView.layer.removeAllAnimations()
            cupView.removeFromSuperview()
        })
        cupView.layer.add(CupViewAnimatation(point:CGPoint(x: view.bounds.width / 2, y: view.bounds.height + 8)), forKey: nil)
        CATransaction.commit()
    }
}

extension ZLGoldCupAnimator {
    final private class CupView: UIView {
        lazy var image = UIImageView(image: #imageLiteral(resourceName: "merchants-trophy-icon"))
        override init(frame: CGRect) {
            super.init(frame: frame)
            self.addSubview(image, pinningEdges: UIRectEdge.all)
        }

        required init?(coder: NSCoder) {
            fatalError("init(coder:) has not been implemented")
        }
    }

    final private class CupViewAnimatation : CAAnimationGroup {
        var touchPoint : CGPoint = .zero
        convenience init(point: CGPoint) {
            self.init()
            touchPoint = point
            self.animations = [positionAnim, transformAnim, opacityAnim ] // , rotateAnim]
            self.duration = timeInterval
            self.isRemovedOnCompletion = true
            self.fillMode = CAMediaTimingFillMode.forwards
        }

        lazy var basePath = CupPathPoint(0.00, 0.00, -0.1, -0.071, -0.136, -0.15, -0.066, -0.444)
        private lazy var cupPaths: [CupPathPoint] = {
            [
                basePath.add(vector: CGVector(dx: 0.15, dy: 0)),
                basePath.add(vector: CGVector(dx: 0.05, dy: 0)),
                basePath.add(vector: CGVector(dx: 0.1, dy: 0)),
                basePath.add(vector: CGVector(dx: -0.05, dy: 0)),
                basePath.add(vector: CGVector(dx: -0.1, dy: 0)),
                basePath.add(vector: CGVector(dx: -0.15, dy: 0)),
            ]
        }()

        private let timeInterval : CFTimeInterval = 1.0
        private lazy var positionAnim: CAKeyframeAnimation = {
            // Position
            var cupPointPath = cupPaths.randomElement()!
            var cupPoint = cupPointPath.multiply(by: 300)
            cupPoint = cupPoint.add(vector: CGVector(dx: touchPoint.x, dy: touchPoint.y))
            let path = UIBezierPath()
            let startPoint = cupPoint.startPoint
            let curve1Point = cupPoint.curve1Point
            let curve2Point = cupPoint.curve2Point
            let endPoint = cupPoint.endPoint
            path.move(to: startPoint)
            path.addCurve(to: endPoint, controlPoint1: curve1Point, controlPoint2: curve2Point)
            let positionAnim = CAKeyframeAnimation(keyPath: "position")
            positionAnim.path = path.cgPath
            positionAnim.calculationMode = CAAnimationCalculationMode.linear
            positionAnim.duration = timeInterval
            return positionAnim
        }()

        private lazy var rotateAnim: CAKeyframeAnimation = {
            // Rotate
            let rotateAnim = CAKeyframeAnimation(keyPath: "transform.rotation")
            let originRotate = CATransform3DRotate(CATransform3DIdentity, -CGFloat(Double.pi / 2), 0, 0, 1)
            let startRotate = CATransform3DRotate(originRotate, CGFloat(Double.pi / 4), 0, 0, 1)
            let toRotate = CATransform3DRotate(originRotate, -CGFloat(Double.pi / 4), 0, 0, 1)
            rotateAnim.values = [ [ originRotate, startRotate, originRotate, toRotate, originRotate ], [ originRotate, toRotate, originRotate, startRotate, originRotate ] ].randomElement()!
            rotateAnim.keyTimes = [ 0, 0.25, 0.5, 0.75, 1 ]
            rotateAnim.duration = timeInterval
            return rotateAnim
        }()

        private lazy var transformAnim: CAKeyframeAnimation = {
            // Scale
            let maxScale: CGFloat = 1.2
            let minScale: CGFloat = 1.0
            let fromTransform = CATransform3DScale(CATransform3DIdentity, minScale, minScale, minScale)
            let byTransform = CATransform3DScale(CATransform3DIdentity, maxScale, maxScale, maxScale)
            let toTransform = CATransform3DScale(CATransform3DIdentity, minScale, minScale, minScale)
            let transformAnim = CAKeyframeAnimation(keyPath: "transform")
            transformAnim.values = [ fromTransform, byTransform, toTransform ]
            transformAnim.keyTimes = [0.0, 0.7, 1]
            transformAnim.timingFunction = CAMediaTimingFunction(name: CAMediaTimingFunctionName.easeOut)
            return transformAnim
        }()

        private lazy var opacityAnim: CAKeyframeAnimation = {
            // Opacity
            let opacityAnim = CAKeyframeAnimation(keyPath: "opacity")
            opacityAnim.values = [1.0, 0.0]
            opacityAnim.keyTimes = [0, 1]
            opacityAnim.duration = timeInterval
            return opacityAnim
        }()
    }

    struct CupPathPoint {
        var startPoint: CGPoint
        var curve1Point: CGPoint
        var curve2Point: CGPoint
        var endPoint: CGPoint
        init(_ startPointX: CGFloat, _ startPointY: CGFloat, _ curve1PointX:CGFloat, _ curve1PointY:CGFloat, _ curve2PointX:CGFloat, _ curve2PointY:CGFloat, _ endPointX: CGFloat, _ endPointY: CGFloat) {
            self.startPoint = CGPoint(x: startPointX, y: startPointY)
            self.curve1Point = CGPoint(x: curve1PointX, y: curve1PointY)
            self.curve2Point = CGPoint(x: curve2PointX, y: curve2PointY)
            self.endPoint = CGPoint(x: endPointX, y: endPointY)
        }

        mutating func add(vector: CGVector) -> CupPathPoint {
            var copy = self
            copy.startPoint.x += vector.dx
            copy.startPoint.y += vector.dy
            copy.curve1Point.x += vector.dx
            copy.curve1Point.y += vector.dy
            copy.curve2Point.x += vector.dx
            copy.curve2Point.y += vector.dy
            copy.endPoint.x += vector.dx
            copy.endPoint.y += vector.dy
            return copy
        }

        mutating func multiply(by value: CGFloat) -> CupPathPoint {
            var copy = self
            copy.startPoint.x *= value
            copy.startPoint.y *= value
            copy.curve1Point.x *= value
            copy.curve1Point.y *= value
            copy.curve2Point.x *= value
            copy.curve2Point.y *= value
            copy.endPoint.x *= value
            copy.endPoint.y *= value
            return copy
        }
    }
}
