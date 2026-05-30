# what are the contents of the project:
// Auth
    $uri === '/auth/register'             && $method === 'POST' => $auth->register(),
    $uri === '/auth/login'                && $method === 'POST' => $auth->login(),
    $uri === '/auth/verify-email'         && $method === 'GET'  => $auth->verifyEmail(),
    $uri === '/auth/resend-verification'  && $method === 'POST' => $auth->resendVerification(),
    $uri === '/auth/forgot-password'      && $method === 'POST' => $auth->forgotPassword(),
    $uri === '/auth/reset-password'       && $method === 'POST' => $auth->resetPassword(),
    $uri === '/auth/change-password'      && $method === 'POST' => $auth->changePassword(),
    $uri === '/auth/refresh'              && $method === 'POST' => $auth->refreshToken(),
    $uri === '/auth/logout'               && $method === 'POST' => $auth->logout(),

    // Places
    $uri === '/places'                    && $method === 'GET'  => $places->getAll(),
    $uri === '/places/new'                && $method === 'GET'  => $places->getNew(),
    $uri === '/places/popular'            && $method === 'GET'  => $places->getPopular(),
    // $uri === '/places'                    && $method === 'POST' => $places->create(),
    $uri === '/places/contribute'         && $method === 'POST' => $places->contribute(),
    $uri === '/places/detail'             && $method === 'GET'  => $places->getById(),
    // $uri === '/places/update'             && $method === 'PUT'  => $places->update(),
    // $uri === '/places/delete'             && $method === 'DELETE' => $places->delete(),

    // Favorites
    $uri === '/favorites'                 && $method === 'GET'  => $favs->get(),
    $uri === '/favorites'                 && $method === 'POST' => $favs->add(),
    $uri === '/favorites'                 && $method === 'DELETE' => $favs->remove(),

    // Users
    $uri === '/users/profile'             && $method === 'GET'  => $users->getProfile(),
    $uri === '/users/profile'             && $method === 'PUT'  => $users->updateProfile(),
    $uri === '/users/top-contributors'    && $method === 'GET'  => $users->getTopContributors(),

    // Reports
    $uri === '/reports'                   && $method === 'POST' => $reports->create(),

    // Admin
    $uri === '/admin/users' && $method === 'GET'  => $admin->getAllUsers(),
    $uri === '/admin/users/block' && $method === 'POST' => $admin->blockUser(),
    $uri === '/admin/places' && $method === 'GET'  => $admin->getAllPlaces(),
    $uri === '/admin/places/pending' && $method === 'GET'  => $admin->getPendingPlaces(),
    $uri === '/admin/places/approve' && $method === 'POST' => $admin->approvePlace(),
    $uri === '/admin/places/delete' && $method === 'DELETE' => $admin->deletePlace(),
    $uri === '/admin/reports' && $method === 'GET'  => $admin->getReports(),
    $uri === '/admin/reports' && $method === 'POST' => $admin->updateReportStatus(),
