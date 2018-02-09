通常情况下，我们的新项目都是使用symfony中的安全控制模块。其中最小粒度的控制就是选民了（voters）。

# symfony中是如何使用选民的？

当我们调用`isGranted()`或者是`denyAccessUnlessGranted()`方法的时候，所有的voters都会被调用。
符合条件的voters会返回true或者false，当为false的时候，symfony就会拒绝用户的访问。

# 控制器中的权限验证

这里使用官方的例子：

```
class PostController extends Controller
{
    /**
     * @Route("/posts/{id}", name="post_show")
     */
    public function show($id)
    {
        // get a Post object - e.g. query for it
        $post = ...;

        // check for "view" access: calls all voters
        $this->denyAccessUnlessGranted('view', $post);

        // ...
    }

    /**
     * @Route("/posts/{id}/edit", name="post_edit")
     */
    public function edit($id)
    {
        // get a Post object - e.g. query for it
        $post = ...;

        // check for "edit" access: calls all voters
        $this->denyAccessUnlessGranted('edit', $post);

        // ...
    }
}
```

可以看到，我们在控制器中调用`denyAccessUnlessGranted`来判断用户是否有权限访问。而这个方法，内部会调用所有的voters。

这个方法通过传入两个参数给voters类的supports，supports通过这两个参数，来判断是否需要作出判断。如果返回true，则进一步调用该voters类中的`voteOnAttribute`来判断当前的访问是否有权限。

## `isGranted`与`denyAccessUnlessGranted`的区别

`denyAccessUnlessGranted`实际上等同于：

```
if (false === $authChecker->isGranted('ROLE_ADMIN')) {
        throw new AccessDeniedException('Unable to access this page!');
}
```

# 创建自定义的voters

这里直接复制官方的例子：

```
// src/Security/PostVoter.php
namespace App\Security;

use App\Entity\Post;
use App\Entity\User;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
use Symfony\Component\Security\Core\Authorization\Voter\Voter;

class PostVoter extends Voter
{
    // these strings are just invented: you can use anything
    const VIEW = 'view';
    const EDIT = 'edit';

    protected function supports($attribute, $subject)
    {
        // if the attribute isn't one we support, return false
        if (!in_array($attribute, array(self::VIEW, self::EDIT))) {
            return false;
        }

        // only vote on Post objects inside this voter
        if (!$subject instanceof Post) {
            return false;
        }

        return true;
    }

    protected function voteOnAttribute($attribute, $subject, TokenInterface $token)
    {
        $user = $token->getUser();

        if (!$user instanceof User) {
            // the user must be logged in; if not, deny access
            return false;
        }

        // you know $subject is a Post object, thanks to supports
        /** @var Post $post */
        $post = $subject;

        switch ($attribute) {
            case self::VIEW:
                return $this->canView($post, $user);
            case self::EDIT:
                return $this->canEdit($post, $user);
        }

        throw new \LogicException('This code should not be reached!');
    }

    private function canView(Post $post, User $user)
    {
        // if they can edit, they can view
        if ($this->canEdit($post, $user)) {
            return true;
        }

        // the Post object could have, for example, a method isPrivate()
        // that checks a boolean $private property
        return !$post->isPrivate();
    }

    private function canEdit(Post $post, User $user)
    {
        // this assumes that the data object has a getOwner() method
        // to get the entity of the user who owns this data object
        return $user === $post->getOwner();
    }
}
```

将该类直接放在`src/Security`文件夹中即可，symfony会自动加载。

# voters的策略

symfony会根据策略来调用voters。有三种策略;

affirmative：默认的策略，有一个选民赋予权限就能够访问
consensus：多数的选民通过，才能够访问
unanimous：所有voters通过才能够访问

# voters中用户权限的判断

```
// src/Security/PostVoter.php

// ...
use Symfony\Component\Security\Core\Authorization\AccessDecisionManagerInterface;

class PostVoter extends Voter
{
    // ...

    private $decisionManager;

    public function __construct(AccessDecisionManagerInterface $decisionManager)
    {
        $this->decisionManager = $decisionManager;
    }

    protected function voteOnAttribute($attribute, $subject, TokenInterface $token)
    {
        // ...

        // ROLE_SUPER_ADMIN can do anything! The power!
        if ($this->decisionManager->decide($token, array('ROLE_SUPER_ADMIN'))) {
            return true;
        }

        // ... all the normal voter logic
    }
}
```
